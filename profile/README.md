<a href="https://prefetch.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Prefetch-io/.github/main/profile/dark.svg">
    <img alt="Prefetch" width="228" src="https://raw.githubusercontent.com/Prefetch-io/.github/main/profile/light.svg">
  </picture>
</a>

### From a company name to its brand, business data, and website content

Give Prefetch a name or URL. Get the company's logo, colors, fonts, and industry, or turn its pages into Markdown and structured JSON.

[Get an API key](https://prefetch.io/dashboard) · [Quickstart](https://docs.prefetch.io/quickstart) · [API docs](https://docs.prefetch.io) · [Connect with MCP](https://docs.prefetch.io/mcp/overview)

## SDKs and tools

[**Python**](https://github.com/Prefetch-io/prefetch-python) ·
[**TypeScript**](https://github.com/Prefetch-io/prefetch-typescript) ·
[**Go**](https://github.com/Prefetch-io/prefetch-go) ·
[**Rust**](https://github.com/Prefetch-io/prefetch-rust) ·
[**PHP**](https://github.com/Prefetch-io/prefetch-php) ·
[**Scrapy**](https://github.com/Prefetch-io/prefetch-scrapy) ·
[**CLI**](https://github.com/Prefetch-io/prefetch-cli)

## Try it with one request

Set `PREFETCH_API_KEY` in your shell. This request looks up a company's brand, contact information, and industry together.

```bash
curl -sS -G https://api.prefetch.io/enrich \
  -H "X-API-Key: $PREFETCH_API_KEY" \
  --data-urlencode "name=Stripe"
```

## What are you building?

| Task | Start with |
| --- | --- |
| Add a logo and color palette to a customer profile | [Brand](https://docs.prefetch.io/company-data/brand) · [Logo CDN](https://docs.prefetch.io/company-data/logo-cdn) |
| Turn company names into domains and business records | [Resolve](https://docs.prefetch.io/company-data/resolve) · [Enrich](https://docs.prefetch.io/company-data/enrich) |
| Build a searchable collection of documentation | [Map](https://docs.prefetch.io/web-data/map) · [Scrape](https://docs.prefetch.io/web-data/scrape) · [Crawl](https://docs.prefetch.io/web-data/crawl) |
| Find sources and research a question | [Search](https://docs.prefetch.io/web-data/search) · [Answers](https://docs.prefetch.io/web-data/answers) |
| Track changes to pricing or product pages | [Monitors](https://docs.prefetch.io/monitors/overview) |

Found a bug? Open an issue in the relevant repository with a small example and your request ID. Keep API keys and private data out of reports.
