---
name: setup
description: Connection, rate-limit, and verification instructions for the Real Return Engine v3.0.6 remote MCP server (https://www.realreturnengine.com/mcp).
---

# Real Return Engine MCP Setup

Real Return Engine is hosted at `https://www.realreturnengine.com/mcp` (Streamable HTTP transport) and requires no API key for its 7 public tools (`get_cross_asset_7y_forecast`, `get_100yr_backtest_summary`, `get_adaptive_strategy_and_guru_audit`, `get_retirement_swr_and_sequence_stress_matrix`, `simulate_custom_portfolio_100yr_stress_test`, `explain_methodology`, and `request_missing_asset_or_feature`). Default summary views keep responses compact; external callers share a 30 requests per 60 seconds per-IP rate limit (`HTTP 429`, `Retry-After: 60`) and a maximum 3-item `POST /mcp` JSON-RPC batch limit.
