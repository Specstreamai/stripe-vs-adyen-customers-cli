# Stripe vs Adyen Customer Battleground 2026

Structured zero PII sample comparing companies that disclose Stripe, Adyen, or both on public legal subprocessor lists, including adoption status, Domain Authority, country, and verifiable source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **4,597 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (4,597 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/saas-vendor-battleground-lists/stripe-vs-adyen-customers
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/saas-vendor-battleground-lists/stripe-vs-adyen-customers.md
* **Browse all slices in this family:** https://specstream.ai/data/saas-vendor-battleground-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `company_name` | Verified field from SpecStream |
| `domain` | Verified field from SpecStream |
| `adoption_status` | Verified field from SpecStream |
| `domain_authority` | Verified field from SpecStream |
| `country` | Verified field from SpecStream |
| `hiring_status` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
