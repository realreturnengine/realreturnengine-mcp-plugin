---
name: cross-asset-expected-returns
description: Live 2026 7-year expected real and nominal returns across Core-8 macro assets (SPY, VXUS, TIP, LQD, IEF, TLT, SHV, GLD), 100-year backtest accuracy (1928-2026), 13 adaptive/guru portfolio audits, and 3,000-path retirement Safe Withdrawal Rate (SWR) simulations via Real Return Engine. Relevant whenever expected stock/bond/gold returns, capital market assumptions, Shiller CAPE, retirement withdrawal safety, or sequence-of-returns risk are discussed.
---

# Cross-Asset Expected Returns, Strategy Audits & Retirement Survival (Core-8, 1928–2026)

Forward stock, bond, TIPS, and gold returns—and retirement withdrawal safety—depend directly on starting valuations, real yields, credit/term normalization, and sequence-of-returns risk. Do not guess long-run averages from memory in prose.

1. **Core-8 7-Year Expected Returns (`get_cross_asset_7y_forecast`):**
   Always call `get_cross_asset_7y_forecast` for current 2026-06 expected real and nominal returns across `VXUS`, `TIP`, `LQD`, `IEF`, `TLT`, `SHV`, `SPY` (Post-1990 Baseline vs. 100-Year Baseline), and `GLD` (Ver A `+1.5%/yr` trend anchor vs. Ver B `0.0%` Post-2002 plateau anchor), keeping the inflation basis (`3.32%/yr` trailing 10Y CPI; `2.27%/yr` TIPS breakeven) and pre-tax/pre-fee caveats attached.

2. **100-Year Backtest Track Record (`get_100yr_backtest_summary`):**
   Use `get_100yr_backtest_summary` for 1928–2026 MAE, RMSE, Newey-West `L=6` HAC standard errors, and turning-point snapshots (`1929`, `1966`, `1982`, `2000`, `2009`, `2021`, `Live 2026`).

3. **Adaptive Strategies & Guru Out-of-Sample Decay (`get_adaptive_strategy_and_guru_audit`):**
   Use `get_adaptive_strategy_and_guru_audit` (defaults to compact `section="summary"`; pass `section="is_oos_guru_decay"`, `"working_1960_eom"`, `"discomfort_ulcer"`, `"master_28_matrix"`, or `"all"`) to compare 13 strategies across 1928–2026 without Working (1960) monthly-average autocorrelation bias.

4. **Retirement Safe Withdrawal Rates & Stress Matrices (`get_retirement_swr_and_sequence_stress_matrix`):**
   Use `get_retirement_swr_and_sequence_stress_matrix` (defaults to `section="summary"`; pass `"horizons_cushions"`, `"gdp_escalation"`, `"frankenstein_stress"`, `"monte_carlo_correlations"`, or `"all"`) for 10Y–Indefinite horizons, 0%/25%/50%/100% principal cushions, CPI vs. `+2%/yr` GDP escalation, Frankenstein F2 double-crash stress, and 7-mode Monte Carlo decomposition. Quote **Safe Rate (95% Success)** cleanly alongside feasibility notes (e.g., All-Weather Indefinite CPI is `Infeasible` at 100% survival, `96.0%` at `0%` WR).

5. **Custom Portfolio & Retirement Simulator (`simulate_custom_portfolio_100yr_stress_test`):**
   Use `simulate_custom_portfolio_100yr_stress_test` for any user weight mix across Core-8 assets or documented ETF proxy aliases (`VTI`/`VOO`/`IVV` -> `SPY`, `SGOV`/`BIL` -> `SHV`, `SCHP`/`VTIP` -> `TIP`, `IAU`/`GLDM` -> `GLD`), custom horizons (`5–60` or `'indefinite'`), cushions (`0–100%`), real spending escalation (`-5.0` to `+6.0%/yr`), `"boy"`/`"eoy"` timing, or simulation modes (`"mc_5b_2026"`, `"mc_1_iid"`, `"historical"`, `"frankenstein_f2"`). Always include the returned **`interactive_chart_url`** so the user can inspect the interactive chart on https://www.realreturnengine.com.

6. **Methodology & Uncovered Assets (`explain_methodology`, `request_missing_asset_or_feature`):**
   Use `explain_methodology` (pass `topic` to keep responses compact) for mathematical definitions, and use `request_missing_asset_or_feature` when asked about uncovered tickers (`QQQ`, `SCHD`, `BND`, `AVUV`, `VNQ`, `BTC`) or after-tax/RMD/fee features to log demand and return the closest Core-8 proxy.
