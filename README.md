<p align="center"><img src="https://raw.githubusercontent.com/builtwith/builtwith/main/newLogoSquare.png" width="120" alt="BuiltWith"></p>

# BuiltWith

BuiltWith tells you which technologies a website uses. You can look up one site to see its technology history, or start with a technology like Shopify and find sites that use it. [Look up a website](https://builtwith.com)

## Try a domain lookup

The Domain API returns the technologies we've seen on a site and when we first and last detected each one. To try it, get an [API key](https://api.builtwith.com), set it in your shell as `BUILTWITH_API_KEY`, and run this request for `builtwith.com`.

```sh
curl --get 'https://api.builtwith.com/v27/api.json' \
  --data-urlencode 'LOOKUP=builtwith.com' \
  --data-urlencode "KEY=${BUILTWITH_API_KEY}"
```

To find Shopify sites that sell to other businesses, use the Lists API at `/lists14/api.json` with `KEY`, `TECH=Shopify` and `BUSINESS_MODEL=B2B`. To get the next page, pass the returned `NextOffset` as `OFFSET`. Keep going until you receive `END`, even if a page is empty.

## Libraries and tools

| What you want to do | Where to start |
| --- | --- |
| Call the API from your app | [Python](https://github.com/builtwith/builtwith-python) · [Node.js](https://github.com/builtwith/builtwith-node-api) · [C#](https://github.com/builtwith/builtwith-csharp-api) |
| Look up sites from a terminal | [CLI for scripts](https://github.com/builtwith/builtwith-official-cli) · [Interactive terminal app](https://github.com/builtwith/builtwith-tui) |
| Connect an AI assistant to BuiltWith | [MCP server](https://github.com/builtwith/builtwith-mcp) · [Node.js and C# SDKs for MCP](https://github.com/builtwith/builtwith-ai-sdk) |
| Adapt a working example | [Code examples](https://github.com/builtwith/builtwith-code-examples) · [Lists API demo](https://github.com/builtwith/listapidemo) |

## API reference

Browse the [API documentation](https://api.builtwith.com) or open the [BuiltWith Postman workspace](https://www.postman.com/builtwithcom/builtwith) to try a request. For a plain-text endpoint reference, use [llms.txt](https://api.builtwith.com/llms.txt). For request parameters and response schemas, use the [REST OpenAPI file](https://raw.githubusercontent.com/builtwith/builtwith/main/postman/specs/rest.openapi.json).

Questions about the data or an integration? [Contact BuiltWith](https://builtwith.com/contact).
