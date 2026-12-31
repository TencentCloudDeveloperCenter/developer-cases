# Triage SaaS support tickets with WorkBuddy Connectors and filter off-hours webhooks on Lighthouse

| Field | Details |
| --- | --- |
| Product or service | WorkBuddy, Tencent Cloud Lighthouse |
| Creator and GitHub handle | Kair Wang (`@kairwang01`) |
| Entry type | Builder-submitted |
| Original project or demo | [kairwang01/workbuddy-ticket-triage-lighthouse](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse) |
| Developer task | Triage HubSpot, Slack, and Zapier support tickets in WorkBuddy and filter off-hours webhooks on Lighthouse |
| Domain or industry (optional) | SaaS support operations / developer workflows |
| Result status | Creator-reported |
| Last updated | 2026-12-31 |

## What I built or did

Small SaaS and engineering teams often hit two separate support bottlenecks: during work hours, ticket context is split across HubSpot, Slack threads, and customer follow-up emails; after hours, form spam and retried webhooks flood team channels or burn paid automation tasks.

In [workbuddy-ticket-triage-lighthouse](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse), I split the workflow into two parts:

1. **Work-hours triage in WorkBuddy (`Plugin -> Connectors`):** Connect the official `HubSpot`, `Slack`, and `Zapier` OAuth connectors and run five short prompts in one chat (`Hy4.1 flash`) to rank open tickets by customer plan and value, search public Slack threads for existing fixes or workarounds, post a revised P0/P1/P2 fix list back to Slack, draft a customer update email, and send it via Zapier only after manual review.
2. **Off-hours webhook guard on a 2-vCPU Tencent Cloud Lighthouse instance:** Run `feedback_webhook_guard.py`, a single-file Python 3 standard-library HTTP service that verifies `X-Webhook-Signature` (HMAC-SHA256), drops disposable/test form spam, deduplicates retried `event_id` deliveries in SQLite, and forwards only high-value (`arr_usd >= 10000`) or `HIGH`-priority tickets to Slack while queueing lower-tier items for work-hours triage.

## What readers can inspect or try

Everything is in [kairwang01/workbuddy-ticket-triage-lighthouse](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse):

- [`feedback_webhook_guard.py`](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse/blob/main/feedback_webhook_guard.py) — Zero-dependency Python 3 webhook filter with a built-in `--http-self-test` mode and `/healthz` endpoint.
- [`tests/test_feedback_webhook_guard.py`](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse/blob/main/tests/test_feedback_webhook_guard.py) — Standard-library `unittest` suite covering HMAC verification, invalid JSON rejection, restart-safe SQLite deduplication, threshold routing, and the 12-delivery loopback self-test.
- [`docs/workbuddy-prompts.md`](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse/blob/main/docs/workbuddy-prompts.md) — Exact 5-prompt WorkBuddy sequence, synthetic ticket dataset, and observed connector boundaries.
- [`examples/sample_events.json`](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse/blob/main/examples/sample_events.json) and [`deploy/webhook-guard.service`](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse/blob/main/deploy/webhook-guard.service) — 12 synthetic webhook payloads and a starter `systemd` unit file.

**Prerequisites:**

- Python 3.10+ (no external packages needed) to run the webhook guard self-test (`python3 feedback_webhook_guard.py --http-self-test`) and unit tests (`python3 -m unittest discover -s tests -v`).
- WorkBuddy International with authorized HubSpot, Slack, and Zapier OAuth connectors to reproduce the live chat workflow.

## Results and limitations

**Creator-reported observations:**

- **Webhook guard local loopback self-test (`--http-self-test`):** Across 12 signed synthetic webhook deliveries (5 customer tickets, 4 retried duplicates, 3 disposable/test noise submissions), the filter dropped all 3 spam/test submissions, skipped all 4 duplicates, routed 3 high-value/high-priority tickets to immediate Slack alerts, and queued 2 lower-tier tickets for weekly triage, using 0 LLM tokens and 0 Zapier intake tasks (7/7 unit tests passing).
- **Live WorkBuddy Connectors test (`Hy4.1 flash`):** WorkBuddy joined HubSpot tickets to linked Company descriptions to separate booked ARR (USD 25,200) from enterprise trial pipeline value (USD 14,400), surfaced engineering workarounds from Slack threads, posted the P0/P1/P2 summary to Slack, held the customer email as an unsent draft until approval, and sent it via `Email by Zapier`.

**Limitations:**

- `--http-self-test` runs over local HTTP (`127.0.0.1`) without sending outbound Slack requests; deploying on a public Lighthouse instance requires placing the server behind TLS (for example, Caddy or Nginx) and configuring firewall rules.
- Deduplication uses a single local SQLite database file, suitable for a single lightweight server rather than multi-node deployments.
- In the live connector run, the connected Slack tools supported reading canvases and posting messages but did not expose a native Slack Canvas creation action, so the detailed plan fell back to a local Markdown file.
- `Email by Zapier` sends from a `zapiermail.com` no-reply address; production customer updates should use a connected company mail account in Zapier so replies return to the team inbox.
- All company names, ARR figures, and email addresses in the repository are synthetic test fixtures.

## Credit and reuse

Created and submitted by Kair Wang (`@kairwang01`). The linked repository [kairwang01/workbuddy-ticket-triage-lighthouse](https://github.com/kairwang01/workbuddy-ticket-triage-lighthouse) is my own original work released under the MIT License; I confirm I have the rights to publish this case summary here, and no third-party code, images, or private customer data are included.
