# Setup Guide — Real Return Engine MCP (`https://www.realreturnengine.com/mcp`)

Real Return Engine runs as a remote Streamable HTTP MCP server at `https://www.realreturnengine.com/mcp` (`v3.0.6`). No local installation, Python runtime, or API key is required.

---

## 1. Claude Code CLI

```bash
claude mcp add --transport http realreturnengine https://www.realreturnengine.com/mcp
```

## 2. Claude Desktop / Cursor / Windsurf (`.mcp.json`)

Add the following to your MCP configuration file:

```json
{
  "mcpServers": {
    "realreturnengine": {
      "type": "http",
      "url": "https://www.realreturnengine.com/mcp"
    }
  }
}
```

---

## 3. Rate Limits & Compact Payloads

* **Rate Limit:** Public external requests across `/api/v1/*` and `POST /mcp` share a **30 requests per 60 seconds per IP** sliding-window limit (`HTTP 429` with `Retry-After: 60` when exceeded).
* **MCP Batch Limit:** `POST /mcp` JSON-RPC 2.0 batch arrays support up to **3 items per request** (`HTTP 400` / `-32600` if exceeded).
* **Compact Default Responses:** `get_adaptive_strategy_and_guru_audit` and `get_retirement_swr_and_sequence_stress_matrix` default to `section="summary"` (`~14–16 KB` JSON / `gzip`-supported) and accept `section="all"` or named sections (`"horizons_cushions"`, `"monte_carlo_correlations"`, `"frankenstein_stress"`, `"working_1960_eom"`, `"discomfort_ulcer"`, etc.) when you need full matrices.

---

## 4. Verify the Connection With Test Questions

1. *"Query Real Return Engine for the 2026 7-year expected real and nominal returns across all Core-8 assets (SPY, VXUS, TIP, LQD, IEF, TLT, SHV, GLD)."*
2. *"Simulate a 40% SPY / 20% VXUS / 25% IEF / 15% TIP portfolio over 30 years at a 4% initial withdrawal rate with end-of-year (eoy) timing and return the Safe Rate (95% Success) plus interactive_chart_url."*
3. *"What is the difference between 2026 MC-5B 95% Success (2.84%/yr) and 100% survival (1.15%/yr) on Classic US 60/40, and how does Real Return Engine verify 10-month trend signals without Working (1960) monthly-average bias?"*
