# ERPNext MCP Server

Connects live ERPNext data to Claude and other MCP clients: outstanding invoices, stock, products, sales reports and customer creation.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Protocol | Model Context Protocol, FastMCP |
| ERP | ERPNext REST API |
| HTTP and config | HTTPX, python-dotenv |

## Architecture

```mermaid
flowchart LR
  C[Claude Desktop / MCP client] <-->|stdio| S[MCP server]
  S -->|REST + API key| E[ERPNext]
```

## Components

| Part | What it does |
|---|---|
| `server.py` | The five tools |
| `erpnext_client.py` | ERPNext REST client |

## Run it

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # then fill in the values
python server.py
```

## Access

This server runs on your own machine and has no web page to sign in to. Access is controlled by the ERPNext API key and secret in the environment. Give that key only to people who should see the data, and use an ERPNext user with the lowest permissions that work.

## Notes

Claude Desktop configuration:

```json
{"mcpServers": {"erpnext": {"command": "python", "args": ["/full/path/to/server.py"],
  "env": {"ERPNEXT_URL": "", "ERPNEXT_API_KEY": "", "ERPNEXT_API_SECRET": ""}}}}
```
