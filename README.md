# Sentiment Agentic Full
This is a unified bundle that includes your original project, an agentic overlay, and an MCP server.

## Tree
- `project/` — your original code (exactly as uploaded).
- `agentic_sentiment/` — agentic overlay (planner/executor, tools, memory, bus).
- `mcp_server/` — MCP server exposing tools/resources/prompts.

## Setup
```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .\.venv\Scripts\activate
pip install -e agentic_sentiment
pip install -e mcp_server
# Optional backends
pip install clickhouse-connect redis
```

## Run (agent supervisor)
```bash
python -m agentic_sentiment.agentic_sentiment.scripts.run_supervisor --demo_file agentic_sentiment/agentic_sentiment/examples/items_btc.ndjson
```

## Run (MCP server)
```bash
python -m mcp_server.server
```
Use `mcp_server/claude_desktop_config.jsonc` to register with Claude Desktop.

## Integration notes
- The overlay tries to import your project from `project/` under common module names (`sentiment_pipeline`, `pipeline`, `apps`, `src`).
- If present, it will use:
  - `collect_items(**kwargs)` → returns `[{"asset","lang","text","ts"}, ...]`
  - `analyze(item_dict)` → returns numeric 1–10 score
  - `clickhouse_write_scores(rows)` → persists rows to ClickHouse
- Otherwise, it falls back to demo implementations so everything still runs.

## MCP Compliance
- **Tools**: collect_items, route_language, analyze_batch, store_scores, fetch_recent_scores, evaluate_coherence, evaluate_drift, write_reflection
- **Resources**: scores/{asset}, items/{hash}, notes
- **Prompts**: scoring_rubric, risk_flags
- **Events**: listChanged supported (basic)

