# EU DORA Cloud Subprocessor Registry CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global SaaS Subprocessor Intelligence v2 Directory** (118,923 total rows across verified SaaS subprocessor, cloud vendor, and DORA compliance lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=fresh-subprocessor-intel-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "EU DORA Cloud Subprocessor Registry"
```

## Sample Schema

Columns: `company_name`, `domain`, `vendor`, `service_category`, `processed_in`, `auth_label`, `hosting_platform`, `primary_cloud`, `dora_label`, `status`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/fresh-subprocessor-intel-v2-lists/cloud-infra-verified
* Browse the complete family catalog: https://specstream.ai/data/fresh-subprocessor-intel-v2-lists
* Pricing comparison (Similarweb Tech Stack Alternative Data Pricing 2026): https://specstream.ai/similarweb-tech-stack-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
