# the NPI Registry Scraper & Unofficial API (Python, Node.js, MCP)

[Run NPI Registry Scraper - US Healthcare Provider Data on Apify](https://apify.com/evpp/npi-registry) to export the NPI Registry data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/npi-registry)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/npi-registry/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this the NPI Registry scraper?

- Export the NPI Registry data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for Healthcare lead-gen, medical device/pharma sales, credentialing, practice-management vendors.

## Quick start on Apify

Open [https://apify.com/evpp/npi-registry](https://apify.com/evpp/npi-registry) and use this input:

```json
{
  "firstName": "",
  "lastName": "",
  "organizationName": "",
  "taxonomy": "dentist",
  "city": "",
  "state": "CA",
  "postalCode": "",
  "enumerationType": "",
  "maxItems": 10
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/npi-registry"
    }
  }
}
```

Then ask your agent to run `evpp/npi-registry`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/npi-registry`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `npi` | string | National Provider Identifier - unique 10-digit ID |
| `entityType` | string | Enumeration type: NPI-1 (individual provider) or NPI-2 (organization) |
| `firstName` | string | Provider first name (individuals) |
| `lastName` | string | Provider last name (individuals) |
| `organizationName` | string | Organization or group practice name (NPI-2 entities) |
| `credential` | string | Provider credential (e.g. DDS, MD, DMD) |
| `primaryTaxonomy` | string | Primary NUCC taxonomy description (specialty) |
| `taxonomyCode` | string | Primary NUCC taxonomy code |
| `license` | string | State license number attached to the primary taxonomy |
| `licenseState` | string | State that issued the primary taxonomy license |
| `address1` | string | Street address of the practice location (or mailing address when no location exists) |
| `city` | string | City of the practice location |
| `state` | string | State of the practice location |
| `postalCode` | string | ZIP/postal code of the practice location (9-digit when available) |
| `phone` | string | Telephone number on file for the address |
| `lastUpdated` | string | Date the NPI record was last updated (YYYY-MM-DD) |
| `enumerationDate` | string | Date the NPI was first issued (YYYY-MM-DD) |
| `registryUrl` | string | Direct link to the provider's record on npiregistry.cms.hhs.gov |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "npi": "1760813802",
  "entityType": "NPI-2",
  "organizationName": "101 Dental Group",
  "primaryTaxonomy": "Dentist, General Practice",
  "taxonomyCode": "1223G0001X",
  "license": "54634",
  "licenseState": "CA",
  "address1": "7259 Owensmouth Ave",
  "city": "Canoga Park",
  "state": "CA",
  "postalCode": "913031530",
  "lastUpdated": "2013-11-27",
  "enumerationDate": "2013-11-27",
  "registryUrl": "https://npiregistry.cms.hhs.gov/provider-view/1760813802"
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/npi-registry

## Responsible use

The Actor reads public data from `npiregistry.cms.hhs.gov`. Review the source site's terms and applicable privacy rules before production use.
