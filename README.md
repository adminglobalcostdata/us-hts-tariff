# US HTS Tariff - 14,300 codes with duty rates

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/us-hts-tariff) ![Licence](https://img.shields.io/badge/licence-Public_domain-blue) ![Records](https://img.shields.io/badge/records-14%2C302-green)

Search 14,302 US Harmonized Tariff Schedule lines: general, special and column 2 duty rates, units, by HTS code or description. Embedded USITC data, pay per record.

## What you get
- **14,302 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [US HTS Tariff - 14,300 codes with duty rates on Apify](https://apify.com/phonic_lily/us-hts-tariff).

## One record
```json
{
  "hts_code": "0101.30.00.00",
  "hs2": "01",
  "hs4": "0101",
  "hs6": "010130",
  "description": "Asses",
  "duty_rate_general": "6.8%",
  "duty_rate_special": "Free (A+,AU,BH,CL,CO,D,E,IL,JO,KR,MA,OM,P,PA,PE,S,SG)",
  "duty_rate_column2": "15%",
  "units": [
    "No."
  ]
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/us-hts-tariff').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~us-hts-tariff/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `hts_code` | HTS code. |
| `hs2` | HS chapter (first 2 digits), derived from the code. |
| `hs4` | HS heading (first 4 digits), derived from the code. |
| `hs6` | HS 6-digit, derived. |
| `description` | Description. |
| `duty_rate_general` | General (column 1) rate; null if none. |
| `duty_rate_special` | Special rate text; null if none. |
| `duty_rate_column2` | Column 2 rate. |
| `units` | Units of quantity; null if none. |

## Data, licence and attribution
USITC Harmonized Tariff Schedule of the United States, a US federal government work in the public domain. Informational only; the official HTS prevails. Null means the source gives no value; it is never 0.

**Licence:** Public domain (US Government work, USITC)

**Attribution:** Source: United States International Trade Commission, Harmonized Tariff Schedule (US Government work, public domain).

Snapshot date: 2026-07. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/us-hts-tariff.html](https://adminglobalcostdata.github.io/datasets/us-hts-tariff.html).

Same theme:
- [EU TARIC Tariff Measures - 162k duties by HS code](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- [UK Tariff Quotas 2026 - 779 quotas with volumes](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- [Canada Customs Tariff: 12,463 Items & Rates](https://github.com/adminglobalcostdata/ca-customs-tariff)
- [Australia Working Tariff: 5,735 Codes & Rates](https://github.com/adminglobalcostdata/au-working-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- [HS Code Duties and Trade Flows: US EU CA AU](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
