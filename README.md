<p align="center"><img src="https://raw.githubusercontent.com/builtwith/builtwith/main/newLogoSquare.png" width="120" alt="BuiltWith"></p>

# BuiltWith

BuiltWith tracks the technologies websites use and when they start or stop using them. Look up a store and you can see its ecommerce platform, analytics tools, and payment providers. Start with a technology instead and you can find its customers, see which other tools they use, or follow its adoption over time.

For a quick lookup, enter a domain on [BuiltWith](https://builtwith.com). To explore a market, start with [Technology Trends](https://trends.builtwith.com). This GitHub profile is where we keep the libraries, command-line tools, and examples for working with the same data in your own projects.

[Domain lookups](#look-up-a-website) · [Website lists](#find-websites-that-use-a-technology) · [API directory](#api-directory) · [Libraries and tools](#libraries-and-tools) · [AI and MCP](#use-builtwith-with-an-ai-assistant) · [Integration examples](#integration-examples)

## Look up a website

Suppose you're researching a company and have its domain. The Domain API gives you its current and historical technology profile in one request. Get a key from the [API dashboard](https://api.builtwith.com), set it in your shell as `BUILTWITH_API_KEY`, and try a lookup on our own site.

```sh
curl --get 'https://api.builtwith.com/v27/api.json' \
  --data-urlencode 'LOOKUP=builtwith.com' \
  --data-urlencode "KEY=${BUILTWITH_API_KEY}"
```

Under `Results[].Result.Paths[].Technologies[]`, each detection has a name and the dates we first and last saw it. The `confidence` score runs from 0 to 1. For company research, look alongside `Result` at `Meta`. Where available, `BusinessModel`, `TargetCustomer`, and `CustomerSize` contain ranked classifications, each with a `Name` and a `Likelihood` from 0 to 100.

If you already have yesterday's profile and want to know what changed, use the Change API with `LOOKUP` and `SINCE`. A value such as `last month` returns additions and removals over that period. For a spreadsheet of domains, the [bulk lookup example](https://github.com/builtwith/builtwith-code-examples/tree/main/bulk-domain-api-async) shows how to submit a batch, resume polling with a saved job ID, and save the results when you retrieve them.

## Find websites that use a technology

Say you want Shopify stores that sell to other businesses. Start with `TECH=Shopify`, filter by `BUSINESS_MODEL=B2B`, and include `META=yes` to get company details with the matching domains.

```sh
curl --get 'https://api.builtwith.com/lists14/api.json' \
  --data-urlencode 'TECH=Shopify' \
  --data-urlencode 'BUSINESS_MODEL=B2B' \
  --data-urlencode 'META=yes' \
  --data-urlencode "KEY=${BUILTWITH_API_KEY}"
```

Read the domain from `Results[].D`. To fetch the next page, send the same filters and pass the exact `NextOffset` value as `OFFSET`. A filtered page can be empty and still have a next page. Stop when `NextOffset` is `END`.

You can narrow the list by another technology (`OTHERTECHS`), target customer (`TARGET_CUSTOMER`), or customer size (`CUSTOMER_SIZE`). For `ECOMMERCE_CATEGORY` and `PRIMARY_BUSINESS`, use the `Id` from the corresponding public catalog. Both catalogs open in a browser without a key. [Ecommerce categories](https://api.builtwith.com/lists14/api.json?ECOMMERCE_CATEGORIES=yes) · [Primary businesses](https://api.builtwith.com/lists14/api.json?PRIMARY_BUSINESSES=yes)

## API directory

All paths below use `https://api.builtwith.com`. The [API documentation](https://api.builtwith.com) has the parameters and supported formats for each endpoint. To send a request and inspect its response, open the [BuiltWith Postman workspace](https://www.postman.com/builtwithcom/builtwith).

### Websites and companies

| When you want to… | API | JSON path |
| --- | --- | --- |
| See a site's technology history | Domain | `/v27/api.json` |
| Get technology counts by group and category | Free | `/free1/api.json` |
| See which technologies a site added or dropped | Change | `/change1/api.json` |
| Look up a batch of domains | Bulk Domain | `POST /v23/domain/bulk` |
| Find a company's website from its name | Company to URL | `/ctu3/api.json` |
| Find keywords associated with a domain | Keywords | `/kw2/api.json` |
| Find websites associated with a social profile | Social | `/social1/api.json` |
| Look up financial reporting for a matched US or UK company | Financial | `/financial1/api.json` |
| Find published VAT, GST, and other registration numbers | VAT and VAT Types | `/vat1/api.json` · `/vat1/types.json` |
| Review trust signals for a domain | Trust | `/trustv2/api.json` |

### Discovery and market research

| When you want to… | API | JSON path |
| --- | --- | --- |
| Find sites using a technology or combination of tools | Lists | `/lists14/api.json` |
| Describe an audience in words, such as “Magento websites in Spain” | Ask | `/ask1/api.json` |
| Find websites containing a keyword | Keyword Search | `/kws1/api.json` |
| Find stores selling a particular product | Product | `/productv1/api.json` |
| See how adoption of a technology changes over time | Trends | `/trends/v6/api.json` |
| Find technologies by meaning when you don't know the product name | Vector Search | `/vector/v1/api.json` |
| Get related technology recommendations for a site | Recommendations | `/rec1/api.json` |
| Find connections between websites | Relationships | `/rv5/api.json` |
| Look up domains sharing an IP address or site identifier | Tags | `/tag1/api.json` |
| Trace current and historical domain redirects | Redirects | `/redirect1/api.json` |

Ask returns a sample by default. Set `COMMIT=true` when you want to run a full report. For Relationships, pass `next_page` as `PAGE` while `more_results` is true, keeping the domain and IP option the same.

### Account and reference data

Use **WhoAmI** (`/whoamiv1/api.json`) to check your key, account limits, and endpoint costs. **Usage** (`/usagev2/api.json`) returns your credit balance. Both accept your API key and consume no credits.

If you're cleaning domains before a bulk import, the [ignored domains](https://api.builtwith.com/ignoresv1/api.json), [ignored suffixes](https://api.builtwith.com/ignoretldsv1/api.json), and [BuiltWith suffix list](https://api.builtwith.com/suffixv1/api.json) describe what we index and which subdomains we treat as separate sites.

## Libraries and tools

| Project | What it's for |
| --- | --- |
| [Python SDK](https://github.com/builtwith/builtwith-python) | Typed synchronous and asynchronous clients. Install with `python -m pip install builtwith-official` and import from `builtwith_official`. |
| [Node.js REST client](https://github.com/builtwith/builtwith-node-api) | Call the REST APIs from JavaScript. The repository documents the `builtwith-api` package and its methods. |
| [C# REST client](https://github.com/builtwith/builtwith-csharp-api) | Use typed response models and sync or async methods in .NET. Install with `dotnet add package BuiltWith`. |
| [Command-line interface](https://github.com/builtwith/builtwith-official-cli) | Use `bw` in shell scripts or export results as JSON, CSV, or a table. Install with `npm install -g builtwith-official-cli`. |
| [Interactive terminal app](https://github.com/builtwith/builtwith-tui) | Browse endpoints, fill in parameters, and inspect results from a menu. Run with `npx @builtwith/tui`. |
| [Lists API demo](https://github.com/builtwith/listapidemo) | Walk through a small application that requests lists of websites by technology. |

With the CLI installed and your key set, these commands answer two common questions about the same site.

```sh
bw domain lookup builtwith.com --liveonly --format table
bw change lookup builtwith.com --since "last month"
```

## Use BuiltWith with an AI assistant

Connect an MCP-compatible assistant to `https://api.builtwith.com/mcp` using `Authorization: Bearer YOUR_BUILTWITH_API_KEY`. Try asking “Which analytics tools has BuiltWith detected on builtwith.com?” The assistant can discover available tools with `tools/list`, then call `domain-lookup` for live technologies or `domain-api` for the full profile. The [MCP server repository](https://github.com/builtwith/builtwith-mcp) includes hosted and local setup instructions. For an application that calls MCP directly, use the [Node.js or C# SDK](https://github.com/builtwith/builtwith-ai-sdk) or the [Python MCP integration](https://github.com/builtwith/builtwith-python/blob/main/docs/mcp.md).

Looking for MCP servers published by other companies? The BuiltWith MCP Registry lets you search the servers we've discovered across the web at `/mcp2/api.json`. Use `/mcp2/categories.json` to browse the available categories. [Browse the registry](https://builtwith.com/mcp-registry)

For applications that need user approval, the device authorization flow starts at `/agent-auth/start` and polls `/agent-auth/token` after the user approves. The Postman workspace also has separate examples for account credit top-ups with an Agent Billing Key, Stripe MPP wallet purchases, and x402 payments in USDC on Base. [Authorization and payment collections](https://github.com/builtwith/builtwith/tree/main/postman/collections) · [x402 payment example](https://github.com/builtwith/builtwith-code-examples/tree/main/x402-payment)

## Integration examples

- **Export a market to CSV.** Start with a technology list, look up each matching domain, and write its stack and company details to a spreadsheet. [Enriched CSV export](https://github.com/builtwith/builtwith-code-examples/tree/main/lists-api-to-csv-enriched)
- **Find customers using two tools together.** Supply the first technology as `TECH` and the second as `OTHERTECHS`. [Two-technology example](https://github.com/builtwith/builtwith-code-examples/tree/main/list-of-websites-using-two-technologies)
- **Follow new detections as they arrive.** With Live Feed access, connect to `wss://sync.builtwith.com/wss/channel/Shopify?KEY=YOUR_API_KEY` to follow Shopify detections, or use `/wss/new` on the same host for the full feed. The Slack example shows how to reconnect and deliver events to a channel. [Live Feed to Slack](https://github.com/builtwith/builtwith-code-examples/tree/main/live-feed-to-slack)
- **Send new sites to your CRM.** These examples take a Live Feed event, enrich the domain, and map the result to a record in [Salesforce](https://github.com/builtwith/builtwith-code-examples/tree/main/live-feed-to-salesforce), [HubSpot](https://github.com/builtwith/builtwith-code-examples/tree/main/live-feed-to-hubspot), or [Pipedrive](https://github.com/builtwith/builtwith-code-examples/tree/main/live-feed-to-pipedrive).

## Other ways to use BuiltWith

If you're researching sites as you browse, the [browser extensions](https://builtwith.com/toolbar) show the technologies on the page you're visiting. Sales teams can bring BuiltWith data into the tools they already use through the [CRM integrations](https://builtwith.com/crm-integrations). For analysis in a warehouse or notebook, the [dataset catalog](https://builtwith.com/datasets) offers files by technology, country, or domain extension in Parquet, XLSX, and TSV.

## Documentation and support

The [plain-text API reference](https://api.builtwith.com/llms.txt) is easy to search or give to a coding assistant. For client generation and validation, use the [REST OpenAPI specification](https://raw.githubusercontent.com/builtwith/builtwith/main/postman/specs/rest.openapi.json). The [specifications directory](https://github.com/builtwith/builtwith/tree/main/postman/specs) also contains the payment specifications and the Live Feed AsyncAPI definition.

For more worked examples, browse the [code examples repository](https://github.com/builtwith/builtwith-code-examples). If you have a question about a detection, your account, or an integration, [contact BuiltWith](https://builtwith.com/contact).
