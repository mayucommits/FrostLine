# FrostLine Setup Guide

This guide configures the SQL data source, Pinecone SOP index, LangGraph agent, and Streamlit console.

## Prerequisites

- Python 3.12
- Docker Desktop, or access to an existing SQL Server instance
- Microsoft ODBC Driver 18 for SQL Server
- A Pinecone API key
- Ollama with `qwen2.5:7b` for local mode, or OpenAI/DeepSeek API credentials
- VS Code with Microsoft's **SQL Server (mssql)** extension (recommended)

Install the dependencies from the repository root:

```powershell
pip install -r requirements.txt
```

## 1. Configure `.env`

Copy `.env.example` to `.env`, then set the values for your environment. Do not commit `.env` or add credentials to this guide.

```dotenv
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_SERVER_DATABASE=ColdChainLogistics
SQL_ADMIN_USER=sa
SQL_ADMIN_PASSWORD=<admin-password>
SQL_AGENT_USER=USR_FDE_RO
SQL_AGENT_PASSWORD=<agent-password>

PINECONE_API_KEY=<pinecone-api-key>
Embeddings_model=LOCAL
Local_Embedding_Model=BAAI/bge-m3
Agent_11m=OLLAMA
```

`Agent_11m` can be `OLLAMA` (default), `OPENAI`, or `DEEPSEEK`. Configure the relevant API key before selecting a cloud provider.

## 2. Start SQL Server

For local development, start SQL Server 2022 with Docker. Choose a strong `sa` password that satisfies SQL Server password policy.

```powershell
docker run -d --name legacy-mssql `
  -e ACCEPT_EULA=Y `
  -e MSSQL_SA_PASSWORD="<strong-sa-password>" `
  -p 1433:1433 `
  -v mssql_data:/var/opt/mssql `
  mcr.microsoft.com/mssql/server:2022-latest
```

Connect as an administrator and create/select the **ColdChainLogistics** database. The application does not use `master` for its data, view, or audit log.

## 3. Ingest logistics data

The ingestion source is `data/raw/dynamic_supply_chain_logistics_dataset.csv`. It creates/replaces `dbo.TBL_SC_FLEET_HIST_RAW` in `ColdChainLogistics`.

```powershell
python scripts/ingest_legacy_data.py
```

Verify as an administrator:

```sql
SELECT COUNT(*) AS total_rows
FROM dbo.TBL_SC_FLEET_HIST_RAW;
```

## 4. Create the agent security layer

Open `scripts/setup_security_and_view.sql` while connected to **ColdChainLogistics** as an administrator.

- Replace its example login password with a unique secret, or provision the login separately.
- Do not rerun it after the schema, view, login, and user exist; it is not idempotent.

It creates `FDE_VIEWS.VW_ACTIVE_FLEET`, creates `USR_FDE_RO`, grants `SELECT` on the view, and denies direct reads of the raw table.

Test using the agent login:

```sql
-- Expected to succeed
SELECT TOP 5 * FROM FDE_VIEWS.VW_ACTIVE_FLEET;

-- Expected to fail
SELECT TOP 5 * FROM dbo.TBL_SC_FLEET_HIST_RAW;
```

## 5. Create the audit table

Connected to **ColdChainLogistics** as an administrator, run:

```sql
CREATE TABLE FDE_VIEWS.AgentAuditLog (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Timestamp DATETIME DEFAULT GETDATE(),
    SessionID VARCHAR(50),
    NodeExecuted VARCHAR(50),
    ToolName VARCHAR(100),
    Content NVARCHAR(MAX)
);

GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```

If the grant says that the database user does not exist, run this once and repeat the grant:

```sql
CREATE USER USR_FDE_RO FOR LOGIN USR_FDE_RO;
GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```

Do not rerun `setup_security_and_view.sql` only to fix that mapping.

## 6. Ingest SOP documents

Place SOP documents in `policy/`; the current document is `policy/Cold_Chain_Incident_SOP_v2.md`.

```powershell
python scripts/ingest_sop_pinecone.py
```

The script uses `fde-sop-index-local` for `LOCAL` embeddings and `fde-sop-index-openai` for `OPENAI` embeddings.

## 7. Run the application

Optional checks:

```powershell
python src/agent_tools.py
python src/orchestrator.py
```

Start the console:

```powershell
streamlit run src/ui.py
```

Example dispatch question:

```text
Find any active shipments near Los Angeles (Latitude ~33.8, Longitude ~-118.1). Check the local weather there, and tell me if the current cargo temperature violates the SOP for fresh perishables.
```

## 8. Verify audit logging

After a question completes, query the audit table as an administrator:

```sql
SELECT TOP 20 *
FROM FDE_VIEWS.AgentAuditLog
ORDER BY LogID DESC;
```

You should see tool calls, tool outputs, and the final answer. If Streamlit prints `Audit Log Failed (Silent)`, verify the agent login, `INSERT` grant, and `SQL_SERVER_DATABASE=ColdChainLogistics`.
