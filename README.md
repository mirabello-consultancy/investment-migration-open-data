---
license: cc-by-4.0
language:
- en
pretty_name: Mirabello Investment Migration Programmes (Open Sample)
size_categories:
- n<1K
tags:
- immigration
- citizenship-by-investment
- golden-visa
- residency-by-investment
- investment-migration
- mcp
configs:
- config_name: default
  data_files: mirabello-open-sample.csv
---

# Mirabello Investment Migration Programmes: Open Sample

A small, openly licensed sample of the investment-migration dataset maintained by **Mirabello Consultancy**
(Zurich, Dubai, Hong Kong): 146 citizenship-by-investment (15) and residence-by-investment / golden visa
(131) programmes, each with its headline minimum investment, path to citizenship, official government
source and the date the figure was last verified.

Figures as of 2026-11-11. Generated 2026-11-12.

## The live source

This file is a snapshot and will go out of date. The current, verified record for every programme is
served by the **Mirabello Immigration Intelligence MCP server**:

- MCP endpoint: https://mcp.mirabelloconsultancy.com/ (manifest: https://mcp.mirabelloconsultancy.com/.well-known/mcp.json)
- REST record per programme: the `mcp_record_url` column
- Human-readable programme pages: the `page_url` column
- Home of this dataset and its downloads: https://www.mirabelloconsultancy.com/open-data
- Mirrors: Hugging Face https://huggingface.co/datasets/mirabello-consultancy/investment-migration-programmes · GitHub https://github.com/mirabello-consultancy/investment-migration-open-data

AI agents and applications should query the MCP server rather than rely on this snapshot.

## Columns

| Column | Meaning |
|---|---|
| `id` | Stable programme id, same as in the MCP server |
| `name`, `country`, `country_code` | Programme, country, ISO 3166-1 alpha-2 |
| `type` | `CBI` citizenship by investment, `RBI` residence by investment / golden visa |
| `status` | `operational`, `emerging` or `announced` (closed programmes are excluded) |
| `min_investment_amount`, `min_investment_currency`, `min_investment_route` | Headline minimum for the main applicant, in the programme's own currency. Empty where the programme has no fixed threshold or no amount is set in law |
| `price_valid_until` | Set when the headline price is a limited-time rate: the date it ends |
| `path_to_citizenship` | `immediate` for CBI; otherwise a one-line summary of the naturalisation route. Empty where the route is still being verified: see the live record |
| `official_source` | The government or regulator page the figure is checked against |
| `last_verified` | Date the record was last verified |
| `page_url`, `mcp_record_url` | Mirabello page and live MCP record |

## How the figures are verified

Every figure is read from the official government source and must match the Mirabello MCP record before it
is published; where the two disagree the figure is withheld, never averaged. Government fees, due
diligence, family costs, processing times and other details are not in this sample: they are in the
live MCP record.

## Verification log

`mirabello-verification-log.csv` records, for the same programmes, which field was verified, when, and against
which official source: 574 field verifications, 364 of them since 1 September 2026. It
contains no figures; the values are in the live MCP record. Columns: `programme_id`, `programme`, `type`,
`field`, `verified_date`, `source_last_checked`, `corroborated_date` (a second source confirmed the
value), `official_source`, `source_tier` (official, or secondary where no official page publishes the figure),
`mcp_record_url`.

## Licence and attribution

This sample is licensed under **CC BY 4.0**. Please attribute it as:

> Source: Mirabello Consultancy (mirabelloconsultancy.com), verified against official sources, as of 2026-11-11.

The licence covers this sample only. The full Mirabello dataset, the Mirabello Investment Migration Index
and its scores, and the provenance layer remain under the Mirabello terms: https://www.mirabelloconsultancy.com/ai

## Not advice

Indicative information only, not legal, tax, immigration or investment advice. Programmes are run by
sovereign governments and can change without notice. Confirm current requirements with the relevant
authority or with a Mirabello specialist: https://www.mirabelloconsultancy.com/contact-us-for-your-free-consultation
