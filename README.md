# FrostLine

An AI dispatch console for cold-chain operations. It combines SQL fleet telemetry, live corridor weather, and indexed SOPs to help dispatchers identify temperature-risk shipments and respond consistently.

## What it does

- Queries a protected SQL Server fleet view for active telemetry.
- Retrieves live weather and corridor conditions from Open-Meteo.
- Searches cold-chain SOPs indexed in Pinecone.
- Uses a LangGraph agent to select and combine the appropriate tools.
- Provides a Streamlit dispatch interface with an SQL-backed audit trail.

## Architecture

```text
Streamlit UI
    |
LangGraph agent
    |-- SQL Server: FDE_VIEWS.VW_ACTIVE_FLEET
    |-- Open-Meteo: corridor conditions
    `-- Pinecone: compliance SOP retrieval

Audit events --> FDE_VIEWS.AgentAuditLog
```

## Quick start

1. Install Python dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and configure your SQL Server, Pinecone API key, agent credentials, and selected LLM provider.

3. Follow the detailed [setup guide](docs/instruction.md) to:

   - start or connect to SQL Server;
   - ingest `data/raw/dynamic_supply_chain_logistics_dataset.csv`;
   - create the secure `FDE_VIEWS.VW_ACTIVE_FLEET` view and agent account;
   - create `FDE_VIEWS.AgentAuditLog`;
   - ingest the SOP documents into Pinecone.

4. Start the application:

   ```powershell
   streamlit run src/ui.py
   ```

## Required configuration

The application expects these settings in `.env`:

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

`Agent_11m` supports `OLLAMA`, `OPENAI`, and `DEEPSEEK`. See the setup guide for provider-specific configuration.

## Example question

```text
Find any active shipments near Los Angeles (Latitude ~33.8, Longitude ~-118.1). Check the local weather there, and tell me if the current cargo temperature violates the SOP for fresh perishables.
```

## Project layout

```text
src/          Streamlit UI, LangGraph orchestration, and agent tools
scripts/      SQL/data ingestion, security setup, and component tests
policy/       SOP documents ingested into Pinecone
data/raw/     Source logistics dataset
docs/         Detailed setup documentation
```

## Security notes

- The agent should connect using `USR_FDE_RO`, not the SQL administrator account.
- The agent is granted `SELECT` only on `FDE_VIEWS.VW_ACTIVE_FLEET` and `INSERT` only on `FDE_VIEWS.AgentAuditLog`.
- Keep credentials in `.env`; never commit that file.
- Run database provisioning scripts as an administrator only in the intended `ColdChainLogistics` database.

## Documentation

For full prerequisites, SQL provisioning, SOP ingestion, audit verification, and troubleshooting, see [docs/instruction.md](docs/instruction.md).
