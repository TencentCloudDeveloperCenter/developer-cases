# WorkBuddy community examples

Independent developers have published these WorkBuddy workflows and integrations. This page links to their original projects so you can inspect the steps, tools, data, and limitations in context. No author code, screenshots, or reports are copied here.

> **Disclosure:** Tencent Cloud Developer Center maintains this index. Inclusion does not imply that an author endorses Tencent Cloud or every WorkBuddy feature. Results and measurements belong to the authors and have not been independently rerun for this index. Links reviewed on 2026-12-23.
>
> **Research only:** The investment examples are not financial advice. Check data rights, timestamps, corporate actions, formulas, and source documents before relying on a result.

## Research reports and data checks

### Micron stock research — MD Shaghaf

[Original project: WorkBuddy MU Stock Research](https://github.com/mdshaghaf/workbuddy-mu-stock-research)

The author uses WorkBuddy to organize public information on Micron, compare semiconductor companies, record prompts, and publish a research PDF. Read the original for the question, prompts, output, and limitations. Verify financial figures and data dates against primary sources before reuse.

### 0700.HK calibration — Yerzhan Panayev

[Original case study: stochastic derivatives engine](https://github.com/Yerzhan2208/stochastic-derivatives-engine/blob/main/docs/workbuddy_calibration_write_up.md)

The author pulls unadjusted and forward-adjusted 0700.HK daily bars through WorkBuddy and a Futu/moomoo connector, then feeds the series into an option-pricing engine. The data adjustment check shows why the input basis matters. Reproduce the data and engine run before citing the reported pricing figures as verified.

### Hong Kong market-data audit and backtest — Joseph Chen

[Original walkthrough: QTrader and WorkBuddy](https://github.com/josephchenhk/qtrader/blob/master/README-WORKBUDDY.md)

The author links two WorkBuddy sessions: an HK.01157 bar-timestamp audit and an HK.00700 backtest using Futu MCP and atabet-trader. The walkthrough checks trading-session gaps, time zones, corporate actions, lot sizes, fees, and a benchmark chart that needed correction. The author distinguishes the open QTrader repository from its successor atabet-trader.

## Tool integrations

### India market-data MCP — Hari

[Original guide: India Quant Research MCP](https://github.com/hari2353/india-quant-research/blob/main/mcp/README.md)

The author documents a read-only market-data MCP server and how to add its command and arguments to WorkBuddy's MCP settings. This is a configuration and integration guide, not a WorkBuddy-generated investment report.

### Hong Kong and US investing assistant — Dennis Kim

[Original English guide](https://github.com/gameworkerkim/vibe-investing/blob/main/02.Investment%20Idea%20Column/AI-Quant/WorkBuddy_EN.md) · [Korean guide](https://github.com/gameworkerkim/vibe-investing/blob/main/02.Investment%20Idea%20Column/AI-Quant/WorkBuddy_KR.md)

The author describes an assistant built around WorkBuddy, Futu MCP, and Hy4 preview, with setup, tool roles, and limitations. It combines the author's analysis with public documentation; do not treat every described step as an independently verified live test.

### Quantitative MCP tools — Talha Gürler

[Original project: StockPredictionPro](https://github.com/talha4111/StockPredictionPro)

The author describes a WorkBuddy and Hy4 preview session calling four local MCP tools for regime, stock snapshot, earnings, and FIFO lot checks. Tool outputs and test status are reported by the author; inspect the original project before attempting to reproduce them.

## Explore WorkBuddy

[Get WorkBuddy on Tencent Cloud International](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.26045436.26045436.26045436&utm_medium=social&utm_id=intl.26045436.26045436.26045436)

To suggest another public project or report a broken link, [open an issue](https://github.com/TencentCloudDeveloperCenter/workbuddy-community-examples/issues). Cite the original author and document your own inputs, tool access, versions, and results when reproducing a workflow.
