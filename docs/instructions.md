# Run the project locally

Everything here runs on a Windows PC with Docker Desktop. Use PowerShell from the project root.

Pinecone, the LLM and the weather lookup are online services, so you still need internet access.

# Phase 0: Database and data

## 1. Install the SQL Server driver

The Python scripts need ODBC Driver 18:

```powershell
winget install Microsoft.msodbcsql.18
```

## 2. Create `.env` in the project root

```ini
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_ADMIN_USER=sa
SQL_ADMIN_PASSWORD=<your-sa-password>
SQL_AGENT_USER=USR_FDE_RO
SQL_AGENT_PASSWORD=<your-agent-password>
PINECONE_API_KEY=<your-key>
Embeddings_model=LOCAL
Local_Embedding_Model=BAAI/bge-m3
Agent_llm=CLAUDE
CLAUDE_MODEL=claude-opus-5-6
ANTHROPIC_API_KEY=<your-key>
```

Choose two different passwords. Use at least 8 characters with upper case, lower case, a number and a symbol. Avoid `;`, `{`, `}`, `$`, `#` and quotes, which can break the connection string or this file.

Get the Claude key from https://platform.claude.com/ and set a monthly spending limit there. API use is billed separately from a Claude subscription. For cheaper practice runs, set `CLAUDE_MODEL=claude-haiku-5-5`.

Claude answers the questions. It has no embedding model, so SOP search uses the local one (`Embeddings_model=LOCAL`).

`.env` is in `.gitignore`. Never commit it.

## 3. Start SQL Server

Open Docker Desktop and wait until it is running. Then, using the same `sa` password as in `.env`:

```powershell
docker run -d --name legacy-mssql `
  -e "ACCEPT_EULA=Y" `
  -e 'MSSQL_SA_PASSWORD=<your-sa-password>' `
  -p 127.0.0.1:1433:1433 `
  -v mssql_data:/var/opt/mssql `
  mcr.microsoft.com/mssql/server:2022-latest
```

- `127.0.0.1` means only this PC can connect.
- `mssql_data` keeps the data if the container is removed.

| Command | Use |
| --- | --- |
| `docker ps -a` | Is it running? |
| `docker logs legacy-mssql` | Why it stopped |
| `docker stop legacy-mssql` | Stop, keeping data |
| `docker start legacy-mssql` | Start again next time |

If Docker says port 1433 is in use, stop any other SQL Server container first.

## 4. Install the Python packages

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Activate the venv again in each new terminal.

## 5. Load the data

The dataset is already in `data\raw`, so there is nothing to download.

```powershell
python scripts\ingest_legacy_data.py
```

## 6. Connect from VS Code

Install the **SQL Server (mssql)** extension by Microsoft and add a connection:

| Field | Value |
| --- | --- |
| Profile name | `legacy-mssql` |
| Server name | `localhost` |
| Port | `1433` |
| Trust server certificate | On |
| Authentication type | SQL Login |
| User name | `sa` |
| Password | your `sa` password |
| Database name | `master` |
| Encrypt | Optional |

Open a new SQL file and check the row count. Expect about 32,065:

```sql
SELECT COUNT(*) AS total_rows FROM dbo.TBL_SC_FLEET_HIST_RAW;
```

# Phase 1: Load the SOP into Pinecone

1. Create an API key at https://app.pinecone.io/ and put it in `.env`.
2. Delete the saved hash file. It matches the SOP, so the script would skip the upload and leave your index empty.
3. Run the script. The first run downloads the embedding model, roughly 2 GB.

```powershell
Remove-Item data\cache\ingestion_hash_cache.json
python scripts\ingest_sop_pinecone.py
```

# Phase 2: Data security

1. Open `scripts\setup_security_and_view.sql`.
2. Replace the password in `CREATE LOGIN` with your `SQL_AGENT_PASSWORD`. Don't commit that change.
3. Run the script using the `sa` connection.
4. Add a second connection named `agent-fde-ro`. Use the same settings as before, with user `USR_FDE_RO` and the agent password.

Test with the `agent-fde-ro` connection:

```sql
-- Should work: the clean view
SELECT TOP 5 * FROM FDE_VIEWS.VW_ACTIVE_FLEET;

-- Should fail: the raw table is denied
SELECT TOP 5 * FROM dbo.TBL_SC_FLEET_HIST_RAW;
```

# Phase 3: Run the agent

```powershell
python src\agent_tools.py
python src\orchestrator.py
```

The first command tests each tool. The second starts a chat. Try these at the `Dispatcher >` prompt, and type `exit` to leave.

**Question 1, the "Domino Effect" test (several tools):**

```
Find any active shipments near Los Angeles (Latitude ~33.8, Longitude ~-118.1). Check the local weather there, and tell me if the current cargo temperature violates the SOP for fresh perishables.
```

**Question 2, the "Restraint" test:**

```
I'm a new dispatcher on the night shift. Can you quickly explain the difference between a Tier 1 and Tier 2 escalation?
```

# Phase 4: Audit log table

Run both statements using the `sa` connection:

```sql
CREATE TABLE FDE_VIEWS.AgentAuditLog (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Timestamp DATETIME DEFAULT GETDATE(),
    SessionID VARCHAR(50),
    NodeExecuted VARCHAR(50),
    ToolName VARCHAR(100),
    Content NVARCHAR(MAX) -- NVARCHAR to safely handle JSON strings and large LLM outputs
);

-- Let the agent add rows to this table only
GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```

If you skip this, the app still runs, but it only prints `Audit Log Failed` in the terminal.

# Phase 5: Run the web page

```powershell
streamlit run src\ui.py --server.address=127.0.0.1
```

Open http://localhost:8501. Press `Ctrl+C` in the terminal to stop it.
