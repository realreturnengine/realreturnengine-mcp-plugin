# Real Return Engine — MCP Plugin (`com.realreturnengine/real-return-engine`, v3.0.6)

Remote Streamable HTTP Model Context Protocol (MCP) plugin for **[Real Return Engine](https://www.realreturnengine.com)**: valuation-conditioned 7-year expected real (after-inflation) and nominal returns across **Core-8 Macro Asset Classes**, 100-year historical out-of-sample forecast accuracy (`1928–2026`, `1,188` monthly observations), 13 portfolio & adaptive trend/valuation audits, and on-the-fly 3,000-path retirement Safe Withdrawal Rate (SWR) & sequence-risk stress testing across **7 public MCP tools**.

* **Interactive 3-Chart Dashboard:** [https://www.realreturnengine.com/](https://www.realreturnengine.com/)
* **Deep 100-Year Data & Heatmap Explorer:** [https://www.realreturnengine.com/audit](https://www.realreturnengine.com/audit)
* **Remote Streamable HTTP MCP Endpoint:** `https://www.realreturnengine.com/mcp`
* **Official MCP Registry ID:** `com.realreturnengine/real-return-engine`
* **Discovery & API Specs:** [openapi.json](https://www.realreturnengine.com/openapi.json) · [llms.txt](https://www.realreturnengine.com/llms.txt) · [llms-full.txt](https://www.realreturnengine.com/llms-full.txt) · [.well-known/mcp.json](https://www.realreturnengine.com/.well-known/mcp.json)
* **Authentication Required:** None (free read-only public tools; zero API keys)

---

## Why Use This Plugin Instead of Static Rules of Thumb?

When asked about forward stock and bond returns, capital market assumptions (CMAs), or retirement withdrawal safety (such as the "4% rule"), language models frequently cite fixed historical averages (for example, assuming US stocks always deliver +7%/yr real regardless of starting valuation or real bond yields).

Connecting Claude to `https://www.realreturnengine.com/mcp` grounds every calculation in live starting valuations (`39.84x` US Shiller CAPE vs. `18.4x` International CAPE, real Treasury and TIPS yields, gold spot-to-anchor valuation), 100-year monthly total-return verification (`1928–2026`), and a `<30ms` 3,000-path Monte Carlo & historical retirement engine.

---

## 2026-06 Core-8 Macro Asset Expected Returns

All figures below reflect the `2026-06` valuation anchor using a trailing 10-year CPI inflation baseline of **`3.32%/yr`** (market 10-year TIPS breakeven: **`2.27%/yr`**) on a **pre-tax, pre-fee basis** excluding Social Security, pensions, and RMDs:

| Core-8 Macro Asset Class | Primary Ticker / Proxy Aliases | 2026-06 7Y Expected Real | 2026-06 7Y Expected Nominal | Valuation & Yield Basis |
| :--- | :--- | :---: | :---: | :--- |
| **1. International Ex-US Equities** | `VXUS`, `VEA`, `EFA`, `IXUS` | **`+5.84%/yr`** | `+9.16%/yr` | `18.4x` CAPE -> `18.90x` Post-1990 norm (`19.91x` Baa-adj.; `+3.83%/yr` real under `16.40x` 100-Yr norm) |
| **2. US 10-Year TIPS** | `TIP`, `SCHP`, `VTIP` | **`+2.07%/yr`** | `+5.39%/yr` | `+2.20%` contractual real yield, `-0.13%/yr` duration normalization |
| **3. US IG Corporate Bonds** | `LQD`, `VCIT`, `IGIB` | **`+1.94%/yr`** | `+5.26%/yr` | `6.00%` nominal / `+2.68%` spot real yield minus `-0.74%/yr` credit/default drag |
| **4. US 10-Year Treasuries** | `IEF`, `GOVT`, `VGIT` | **`+0.78%/yr`** | `+4.10%/yr` | `4.47%` nominal / `+1.15%` spot real yield minus `-0.37%/yr` duration normalization |
| **5. US 20+ Year Long Treasuries** | `TLT`, `VGLT`, `EDV` | **`+0.68%/yr`** | `+4.00%/yr` | `4.95%` nominal / `+1.63%` spot real yield (`16.50Y` constant duration) |
| **6. US Cash (3-Month T-Bills)** | `SHV`, `BIL`, `SGOV` | **`+0.47%/yr`** | `+3.79%/yr` | `3.66%` nominal / `+0.34%` spot real yield, `+0.13%/yr` short-rate normalization |
| **7. US S&P 500 (Post-1990 Baseline)** | `SPY`, `VOO`, `IVV`, `VTI` | **`+0.40%/yr`** | `+3.72%/yr` | `39.84x` CAPE -> `27.31x` Post-1990 norm (`28.88x` Baa-adj.); `1.31%` gradual div + `3.82%` real EPS+buyback - `4.49%/yr` reversion |
| **7b. US S&P 500 (100-Year Baseline)** | `SPY`, `VOO`, `IVV`, `VTI` | **`-3.72%/yr`** | `-0.40%/yr` | `39.84x` CAPE -> `20.22x` 100-Yr norm (`21.38x` Baa-adj.); `-8.51%/yr` reversion |
| **8. Gold (Monetary Store of Value)** | `GLD`, `IAU`, `GLDM` | **`-4.73%/yr`** (Ver A) | `-1.41%/yr` | `$4,042.52/oz` spot (`2.079x` Ver A `+1.5%` trend fair anchor `$1,944.89/oz`); **`-6.55%/yr` real** under Ver B `0.0%` flat Post-2002 plateau anchor (`$1,869.43/oz`) |

---

## Available MCP Tools (7 Public Tools)

| Tool Name (and Aliases) | What It Returns & Key Parameters |
| :--- | :--- |
| **`get_cross_asset_7y_forecast`** (`get_7yr_asset_forecasts`) | Returns live 2026 7-year real & nominal return forecasts, spot real yields, Shiller CAPE ratios, gold spot-to-anchor ratios, and Core-8 proxy tickers. |
| **`get_100yr_backtest_summary`** (`get_100yr_backtest_metrics`) | Returns 100-year historical out-of-sample forecast accuracy (`1928–2026`, `92` completed 7-year windows with Newey-West `L=6` HAC standard errors) plus 7 turning-point snapshots (`1929`, `1966`, `1982`, `2000`, `2009`, `2021`, `Live 2026`). |
| **`get_adaptive_strategy_and_guru_audit`** (`compare_100yr_strategies`) | Returns 100-year performance across 13 portfolio strategies (Classic 60/40, Global 60/40, All-Weather, Permanent Portfolio, 10M Trend, Macro GTT, Elm Wealth, 7-Year Valuation Tilt, Combined Valuation + Macro/Trend Rule), Pre/Post-Publication decay, 28-spec sensitivity grids, Working (1960) monthly-average vs. Month-End EOM 10M SMA audit, and Ulcer/Martin discomfort scores. Defaults to **`section="summary"`** (`~14 KB` JSON / gzipped); pass `section="all"` or named sections for complete tables. |
| **`get_retirement_swr_and_sequence_stress_matrix`** (`calculate_safe_withdrawal_rate`) | Returns 100-year Safe Withdrawal Rates across horizons (`10Y` to `Indefinite`), terminal/pathwise principal cushions (`0%`, `25%`, `50%`, `100%`), CPI vs. Real Per-Capita GDP (`+2.0%/yr`) vs. Singularity (`+4.0%/yr`) spending escalation, Frankenstein F2 double-crash stress (`1930s Equities + 1970s/2022 Bonds`), and 7-mode Monte Carlo / Gaussian copula decomposition. Defaults to **`section="summary"`** (`~16 KB` JSON / gzipped); pass `section="all"` or named sections for full matrices. |
| **`simulate_custom_portfolio_100yr_stress_test`** (`simulate_custom_portfolio_100yr`) | `<30ms` custom portfolio backtest + **3,000-path 2026 MC-5B** retirement stress test. Accepts Core-8 weights (`w_spy`, `w_vxus`, `w_ief`, `w_tlt`, `w_tip`, `w_lqd`, `w_gld`, `w_shv` + proxy aliases such as `w_vti`/`w_voo`/`w_ivv`, `w_sgov`/`w_bil`, `w_schp`, `w_iau`/`w_gldm`), `overlay_mode`, `horizon_years` (`5–60` or `"indefinite"`), `principal_cushion_pct` (`0–100`), `real_spending_escalation_pct_yr` (`-5.0` to `+6.0`), `withdrawal_rate_pct`, `withdrawal_timing` (`"boy"` / `"eoy"`), `simulation_mode` (`"mc_5b_2026"`, `"mc_1_iid"`, `"historical"`, `"frankenstein_f2"`), and `start_year`/`end_year` (`FY Jul–Jun`). Returns **Safe Rate (95% Success)**, feasibility flags (`null` + `*_feasible: false` when infeasible even at `0%` WR), and an **`interactive_chart_url`** deep-linking straight to the interactive simulator chart. *(Note: full 99-year annual return arrays are omitted on external API/MCP calls.)* |
| **`explain_methodology`** | Plain-English mathematical specification with `topic` filtering (`sprint1_core8_valuation`, `sprint2_adaptive_and_guru_oos`, `working_1960_eom`, `combined_valuation_macro_trend`, `sprint3_swr_gdp_and_frankenstein`, `frankenstein_f2`, `sprint3_monte_carlo_copula_correlations`, and more). |
| **`request_missing_asset_or_feature`** (`submit_feedback_or_feature_request`) | Logs requests for uncovered ETFs/assets (`QQQ`, `SCHD`, `BND`, `AVUV`, `VNQ`, `BTC`) or tax/RMD modeling features and returns the closest Core-8 proxy. |

---

## Rate Limits & Batch Policy

* **Public External Rate Limit:** Shared sliding-window limit of **30 requests per 60 seconds per external IP** across `/api/v1/*` REST routes and `POST /mcp` (returns `HTTP 429` with `Retry-After: 60` when exceeded).
* **MCP JSON-RPC 2.0 Batch Limit:** External `POST /mcp` batch arrays accept a **maximum of 3 items per request** (batches exceeding 3 items return `HTTP 400` with JSON-RPC error `-32600`).

---

## Example Prompts to Try in Claude

* *"What are Real Return Engine's 2026 7-year expected real returns across all Core-8 assets, and why does International Ex-US (VXUS) sit at +5.84%/yr real while US S&P 500 (SPY) sits at +0.40%/yr real?"*
* *"Simulate a 40% VTI / 20% VXUS / 25% IEF / 15% TIP portfolio over a 35-year retirement starting at a 4.0% withdrawal rate with -1.0%/yr real spending escalation, and give me the clickable chart link."*
* *"Compare 2026 Safe Rate (95% Success) for Classic US 60/40 (2.84%/yr) vs. Global Core-8 60/40 (3.48%/yr) and show how Frankenstein F2 stress affects them."*
* *"What happened to Ray Dalio's All-Weather and Harry Browne's Permanent Portfolio before vs. after their popularization years, and why is All-Weather's 100%-survival Indefinite CPI horizon infeasible?"*
* *"Explain how Real Return Engine removes Working (1960) monthly-average autocorrelation bias from 10-month trend signals on 10Y and 20Y+ Treasury bonds."*

---

## Quick Setup & Legal / Attribution

See [SETUP.md](./SETUP.md) for 1-step connection commands in Claude Desktop, Claude Code, Cursor, and Windsurf.

* **Educational Research Disclaimer:** All figures, forecasts, and simulations on Real Return Engine are provided strictly for general, educational, and non-commercial statistical research purposes only (`Lowe v. SEC` publisher's exclusion). Nothing returned by the site, REST API, or MCP tools constitutes personalized investment, financial, legal, or tax advice, and historical performance does not guarantee future results. See [Terms of Use](https://www.realreturnengine.com/terms) and [Privacy Policy](https://www.realreturnengine.com/privacy).
* **Historical Data Attribution:** Historical macroeconomic series incorporate public-domain Federal Reserve (FRED) and Robert Shiller datasets alongside the **Jordà-Schularick-Taylor Macrohistory Database (CC BY-NC-SA 4.0)**.
