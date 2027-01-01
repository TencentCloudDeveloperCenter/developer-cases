# What happens when two MCP tools disagree about Micron?

Talha Gürler · [@talha4111](https://github.com/talha4111) · [Project on GitHub](https://github.com/talha4111/StockPredictionPro)

| Field | Details |
| --- | --- |
| Product or service | [Get WorkBuddy](https://www.workbuddy.ai/?fromSource=intl.26222237.26222237.26222237&utm_medium=social&utm_id=intl.26222237.26222237.26222237) |
| Creator and GitHub handle | Talha Gürler (`@talha4111`) |
| Entry type | Builder-submitted |
| Original project or demo | [StockPredictionPro — MU walkthrough and tool outputs](https://github.com/talha4111/StockPredictionPro/blob/main/docs/workbuddy_mu_walkthrough.md) |
| Developer task | Trace how WorkBuddy handled a positive stock signal and a conflicting market risk rule across four local MCP tools in the same run. |
| Domain | Local MCP tools and quantitative market research |
| Result status | Creator-reported. Library maintainers have not rerun this workflow. |
| Last updated | January 1, 2027 |

## What I built or did

I connected [StockPredictionPro](https://github.com/talha4111/StockPredictionPro) to WorkBuddy (`Hy4 preview`) via a local read-only Python `stdio` JSON-RPC 2.0 MCP server ([`mcp_server.py`](https://github.com/talha4111/StockPredictionPro/blob/main/mcp_server.py)) exposing four quantitative tools: `get_market_regime`, `get_stock_quant_snapshot`, `check_earnings_catalyst`, and `inspect_fifo_lots`.

I asked WorkBuddy to evaluate three stocks, including Micron (`MU`), and recommend staged sizing. The most informative part of the run was a direct contradiction between two tools: `MU` passed every stock-level check, while the macro regime tool returned a high-fear risk rule. Instead of blindly echoing the positive stock badge, WorkBuddy reconciled both tools and explained why waiting for a deeper zone produced a stronger risk/reward profile.

## What readers can inspect or try

Open sections 2 and 3 of the [MU walkthrough](https://github.com/talha4111/StockPredictionPro/blob/main/docs/workbuddy_mu_walkthrough.md) to compare the raw tool JSON responses before reading the final recommendation.

| Tool output | What happened in this run (`2026-11-20` snapshot) |
| --- | --- |
| Stock snapshot | `get_stock_quant_snapshot` showed `MU` at `$690.44` passing `5/5` stock-level checks inside Zone 1 (`$665.16–$714.80`), with a `67%` 15-day Triple-Barrier win estimate and `$832.36` first target (`$562.42` stop). |
| Market conditions | `get_market_regime` returned `VIX 29.91` (`+55%` in 5 days, high-risk defensive regime) along with an explicit policy rule (`hunter_rule`) advising against rushing into Zone-1 entries. |
| Conflict resolution | WorkBuddy gave the macro rule priority and backed it with reward-to-risk math: entering Zone 1 at `$690.44` offered `1.11R` to Target 1, whereas waiting for the Zone-2 midpoint (`$616.18`) improved payoff to `4.02R`. `inspect_fifo_lots` added existing position/cost-basis context, and `check_earnings_catalyst` exposed a 1-day fiscal-period vs. release-date offset. |

### Minimal WorkBuddy MCP configuration (`~/.workbuddy-ai/mcp.json`)

```json
{
  "mcpServers": {
    "stockpredictionpro": {
      "command": "python",
      "args": [
        "/absolute/path/to/StockPredictionPro/mcp_server.py"
      ]
    }
  }
}
```

**Prerequisites:** Python 3.10+ and dependencies from the repository's `requirements.txt`. All four MCP tools are read-only and run locally over `stdio` without requiring paid API keys for the core market snapshot.

## Results and limitations

**Creator-reported outcome:**

Watching WorkBuddy resolve a contradiction between my own tool outputs exposed a backend design gap: isolated per-stock signals should not emit a buy badge without checking macro, news, and portfolio guardrails first. Returning explicit policy rules (such as `hunter_rule`) alongside raw numbers gave the agent a deterministic tie-breaker. Afterward, I codified that hierarchy into the backend's 6-layer **Unified Verdict Engine** ([`web/components/unified_verdict.py`](https://github.com/talha4111/StockPredictionPro/blob/main/web/components/unified_verdict.py)), combining News Shock Veto, Macro/VIX Regime, 15-Day Triple-Barrier AI, an 8-gate Dip Hunter (`R/R >= 1.5`), Earnings Window, and a fail-closed FIFO Portfolio Brake before JSON is returned.

**Limitations:**

- This example records a single point-in-time run (`2026-11-20`) using `Hy4 preview` and live market data; other dates, tickers, or models will produce different values.
- Live market fetches depend on third-party public endpoints (such as Yahoo Finance), which can rate-limit or return incomplete fields; the current codebase handles missing upstream data fail-closed rather than assuming safe defaults.
- StockPredictionPro is built for quantitative software research and educational purposes only; nothing in this case is financial or investment advice.

## Credit and reuse

Created and submitted by [Talha Gürler](https://github.com/talha4111) (`@talha4111`). The linked repository [StockPredictionPro](https://github.com/talha4111/StockPredictionPro) is my own original work released under the MIT License; I confirm I have the rights to publish this case summary and configuration snippet here, and no third-party code, images, or private customer data are included.
