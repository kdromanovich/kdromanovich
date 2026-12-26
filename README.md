# Daniil Karpliuk

**AI & Automation Engineer** · Vietnam, UTC+7 · Open to fully remote work

I build Python services and n8n workflows that connect business systems, search documents and put people in charge of sensitive decisions.

[Email](mailto:kdromanovich1@gmail.com) · [Telegram](https://t.me/kdromanovich) · [По-русски](https://github.com/kdromanovich/kdromanovich/blob/main/README_RU.md)

The examples run locally on synthetic data without paid API keys. For a quick business example, [trace a three-dollar payout discrepancy](https://github.com/kdromanovich/settlefold/blob/main/docs/demo.gif).

## Three engineering questions

| Question | Project | Evidence |
|---|---|---|
| Does hybrid search always help? | [RAG Knowledge Assistant](https://github.com/kdromanovich/rag-knowledge-assistant) · FastAPI, pgvector, Redis · [48 s demo](https://github.com/kdromanovich/rag-knowledge-assistant/blob/main/docs/demo.gif) | [90 labeled questions](https://github.com/kdromanovich/rag-knowledge-assistant/blob/main/docs/evaluation.md). With eight pages per batch, MiniLM put the right page first in 52 of 58 answerable cases. Fusion did so in 50. MiniLM’s cutoff admitted 40 of 58. |
| Can the pass rate hide an agent regression? | [Traceweigh](https://github.com/kdromanovich/traceweigh) · Python CLI and library · [41 s demo](https://github.com/kdromanovich/traceweigh/blob/main/docs/demo.gif) | Both versions passed 3 of 4 cases. The candidate requested [400 cents on a 200-cent approval](https://github.com/kdromanovich/traceweigh/blob/main/examples/returns/candidate.jsonl#L3). [Gate report](https://github.com/kdromanovich/traceweigh/blob/main/docs/blocked.md) · [Local model trial, 64 tickets](https://github.com/kdromanovich/traceweigh/blob/main/docs/routing.md). |
| What happens when a callback fails? | [AI Integration Service](https://github.com/kdromanovich/ai-integration-service) · PostgreSQL, Celery · [43 s demo](https://github.com/kdromanovich/ai-integration-service/blob/main/docs/demo.gif) | [32 submissions, one job](https://github.com/kdromanovich/ai-integration-service/blob/main/docs/drill.md). The notification retried without repeating the finished operation. The receiver also needs to recognize retries. |

## Business workflows

- [InvoiceGuard](https://github.com/kdromanovich/invoiceguard-n8n-invoice-processing) checks bills against orders and receipts. [Two invoices competed for one unit](https://github.com/kdromanovich/invoiceguard-n8n-invoice-processing/blob/main/docs/demo.txt). One became a draft, one went to review. No payment.
- [Multi-Agent Business Assistant](https://github.com/kdromanovich/multi-agent-business-assistant) [resumed a LangGraph workflow after a failure](https://github.com/kdromanovich/multi-agent-business-assistant/blob/main/docs/demo.txt). The calculation survived. The reviewer submitted the same approval twice. The service recorded it once. Nothing was sent.
- [Settlefold](https://github.com/kdromanovich/settlefold) reconciles two CSV exports in SQLite. [A refund revised from 8 to 11 USD](https://github.com/kdromanovich/settlefold/blob/main/README.md#demo) blocks the next close until the books agree.
- [AI Content Operations](https://github.com/kdromanovich/ai-content-operations-platform) tracks approvals and [13 publication receipts](https://github.com/kdromanovich/ai-content-operations-platform/blob/main/docs/demo.txt). A late reply completes the set of links. Audience access remains unverified.

## More tools

[AckLab](https://github.com/kdromanovich/acklab) tests HTTP retries in TypeScript. [Changing the key created a second ticket](https://github.com/kdromanovich/acklab/blob/main/docs/demo.gif). [Scanpair](https://github.com/kdromanovich/scanpair) [flags missing pages and possible duplicates](https://github.com/kdromanovich/scanpair/blob/main/docs/review.png) before indexing.

[RevenueFlow](https://github.com/kdromanovich/revenueflow-n8n-lead-orchestration) routes leads and [handles an unconfirmed alert](https://github.com/kdromanovich/revenueflow-n8n-lead-orchestration/blob/main/docs/demo.txt). [PulseOps](https://github.com/kdromanovich/pulseops-n8n-api-reliability) [closes an incident after two successful checks](https://github.com/kdromanovich/pulseops-n8n-api-reliability/blob/main/docs/demo.txt). [MarketPulse](https://github.com/kdromanovich/marketpulse-n8n-marketplace-trend-radar) [breaks down its listing scores](https://github.com/kdromanovich/marketpulse-n8n-marketplace-trend-radar/blob/main/docs/demo.txt) for a single search query.

I use Codex and other AI tools for implementation, testing and review. To discuss a pilot, [send a short description](mailto:kdromanovich1@gmail.com) of the process, a recurring failure and the outcome you need. Please leave out private data.
