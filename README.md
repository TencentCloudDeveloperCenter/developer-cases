# Tencent Cloud developer case library

Explore projects built with Tencent Cloud International products. Each case links to the creator’s original work so you can inspect the setup, prompts or results and decide what to reuse.

## WorkBuddy examples by task

### Connect tools with the Model Context Protocol (MCP)

| Task | What to look for | Creator |
| --- | --- | --- |
| [Connect WorkBuddy to an Indian stock market data server](cases/workbuddy-india-market-data-mcp.md) | Command and arguments for a read-only MCP server | Hari |
| [Use local MCP tools for stock research](cases/workbuddy-quant-mcp-tools.md) | Four tool calls covering market regimes, stock snapshots, earnings and FIFO lots | Talha Gürler |
| [Build an assistant for Hong Kong and US stocks](cases/workbuddy-investing-assistant.md) | How WorkBuddy, Futu MCP and Hy4 work together, with English and Korean guides | Dennis Kim |

### Check market data and backtest a strategy

| Task | What to look for | Creator |
| --- | --- | --- |
| [Audit Hong Kong market data before backtesting](cases/workbuddy-hong-kong-market-data-audit.md) | Timestamp gaps, time zones and a benchmark chart correction in a Futu MCP workflow | Joseph Chen |
| [Compare adjusted and unadjusted 0700.HK prices](cases/workbuddy-0700hk-calibration.md) | How the choice of price series affects option pricing | Yerzhan Panayev |

### Research a company

| Task | What to look for | Creator |
| --- | --- | --- |
| [Research Micron and compare semiconductor companies](cases/workbuddy-micron-stock-research.md) | The author’s research question, WorkBuddy prompts and PDF report | MD Shaghaf |

### Automate team and webhook workflows

| Task | What to look for | Creator |
| --- | --- | --- |
| [Triage HubSpot, Slack, and Zapier tickets and filter off-hours webhooks on Lighthouse](cases/workbuddy-ticket-triage-lighthouse.md) | Five-prompt WorkBuddy Connectors workflow plus a zero-dependency Python webhook filter with loopback self-test | Kair Wang (`@kairwang01`) |
| [Catch missing fields before a report shows zero](cases/workbuddy-adapter-field-check.md) | A WorkBuddy example in Bahasa Indonesia with Python tests for missing, null, invalid-type and possibly renamed fields | Naza (`@nazaa-arch`) |

The six initial team-curated pages above summarize public creator projects and link to the originals; builder-submitted cases are labeled in their entry metadata. Creator-reported results are labeled; maintainers have not independently rerun these workflows. Inclusion does not imply creator endorsement of Tencent Cloud or every product feature.

## Contribute a case

Read [Contributing](CONTRIBUTING.md), copy the [case template](CASE_TEMPLATE.md), and open a pull request. You can also [suggest a project in an issue](https://github.com/TencentCloudDeveloperCenter/developer-cases/issues) so a maintainer can help prepare the page.

## How this library works

A case explains a developer task, the project or workflow, what readers can inspect, and known limitations. Builder-submitted cases can be merged after a short review of authorship or permission, links, clarity, and obvious secret or safety issues. **A maintainer rerun is not required.** A team-written case follows the same format and credits its creator.

The original project remains the source for full instructions, code, data, and licenses. A public project link does not by itself authorize copying its assets here. Financial-research cases describe workflows and are not investment advice.

## Try WorkBuddy

Visit the [official WorkBuddy website](https://www.workbuddy.ai/?fromSource=intl.26223166.26223166.26223166&utm_medium=social&utm_id=intl.26223166.26223166.26223166). The library team maintains this link separately from the creators’ projects.
