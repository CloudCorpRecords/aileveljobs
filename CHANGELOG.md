# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.jobsbylevel/level-jobs MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_jobs`, `latest_ai_jobs`, `get_job`, `market_stats`, `list_companies_by_ai_level`, `salary_stats`, `top_hiring_companies`, `get_level_definitions` — the full captured surface, 8 of 8 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `aileveljobs error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
