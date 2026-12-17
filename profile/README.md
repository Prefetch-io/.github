<div align="center">

<a href="https://prefetch.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Prefetch-io/.github/main/profile/dark.svg">
    <img alt="Prefetch" width="260" src="https://raw.githubusercontent.com/Prefetch-io/.github/main/profile/light.svg">
  </picture>
</a>

### From a company name to its brand, business data, and website content

Give Prefetch a name or a URL. Get back the logo, colors, fonts, and industry,<br>
or turn any page into clean Markdown and structured JSON.

<a href="https://prefetch.io/dashboard"><img src="https://img.shields.io/badge/Get_an_API_key-F7B00A?style=for-the-badge&logoColor=1A0618" alt="Get an API key"></a>
<a href="https://docs.prefetch.io/quickstart"><img src="https://img.shields.io/badge/Quickstart-1A0618?style=for-the-badge" alt="Quickstart"></a>
<a href="https://docs.prefetch.io"><img src="https://img.shields.io/badge/API_docs-1A0618?style=for-the-badge" alt="API docs"></a>
<a href="https://docs.prefetch.io/mcp/overview"><img src="https://img.shields.io/badge/Connect_with_MCP-1A0618?style=for-the-badge" alt="Connect with MCP"></a>

<img src="https://img.shields.io/badge/license-MIT-F7B00A" alt="MIT license">
<img src="https://img.shields.io/badge/SDKs-Python_·_TypeScript_·_Go_·_Rust_·_PHP-1A0618" alt="SDKs">

</div>

---

## Try it in one request

Set `PREFETCH_API_KEY` in your shell. This call looks up a company's brand, contact details, and industry in one go.

```bash
curl -sS -G https://api.prefetch.io/enrich \
  -H "X-API-Key: $PREFETCH_API_KEY" \
  --data-urlencode "name=Stripe"
```

Or from the terminal with the CLI:

```bash
npm install -g github:Prefetch-io/prefetch-cli
prefetch brand stripe.com
prefetch scrape https://example.org --markdown > page.md
```

## What Prefetch does

| Endpoint | What you get |
| --- | --- |
| [**Brand**](https://docs.prefetch.io/company-data/brand) | Logos, color palette, fonts, and design tokens for any company |
| [**Resolve**](https://docs.prefetch.io/company-data/resolve) | The right domain for a company name, even an ambiguous one |
| [**Enrich**](https://docs.prefetch.io/company-data/enrich) | Brand, contact details, and industry in a single profile |
| [**Scrape**](https://docs.prefetch.io/web-data/scrape) | Any page as Markdown, HTML, links, or a screenshot, with JavaScript rendered |
| [**Map**](https://docs.prefetch.io/web-data/map) · [**Crawl**](https://docs.prefetch.io/web-data/crawl) | Every URL on a site, then every page as Markdown, in the background |
| [**Search**](https://docs.prefetch.io/web-data/search) · [**Answers**](https://docs.prefetch.io/web-data/answers) | Web results with page content, or a sourced answer to a question |
| [**Monitors**](https://docs.prefetch.io/monitors/overview) | Alerts when a pricing page, changelog, or product page changes |
| [**Logo CDN**](https://docs.prefetch.io/company-data/logo-cdn) | A logo for any domain from a single image URL |

Scrape, Brand, Enrich, and other company endpoints also run as background batches over many URLs, and every endpoint is available to AI agents over [MCP](https://docs.prefetch.io/mcp/overview).

## SDKs and tools

<a href="https://github.com/Prefetch-io/prefetch-python"><img align="right" src="https://img.shields.io/badge/Python-1A0618?style=for-the-badge&logo=python&logoColor=F7B00A" alt="Python"></a>

**[prefetch-python](https://github.com/Prefetch-io/prefetch-python)** · A small synchronous client with no dependencies

```bash
pip install git+https://github.com/Prefetch-io/prefetch-python
```
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-typescript"><img align="right" src="https://img.shields.io/badge/TypeScript-1A0618?style=for-the-badge&logo=typescript&logoColor=F7B00A" alt="TypeScript"></a>

**[prefetch-typescript](https://github.com/Prefetch-io/prefetch-typescript)** · Fully typed requests and responses for Node.js 20+

```bash
npm install github:Prefetch-io/prefetch-typescript
```
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-go"><img align="right" src="https://img.shields.io/badge/Go-1A0618?style=for-the-badge&logo=go&logoColor=F7B00A" alt="Go"></a>

**[prefetch-go](https://github.com/Prefetch-io/prefetch-go)** · Context-aware client on the standard library

```bash
go get github.com/Prefetch-io/prefetch-go
```
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-rust"><img align="right" src="https://img.shields.io/badge/Rust-1A0618?style=for-the-badge&logo=rust&logoColor=F7B00A" alt="Rust"></a>

**[prefetch-rust](https://github.com/Prefetch-io/prefetch-rust)** · Async client on reqwest and Tokio

```bash
cargo add --git https://github.com/Prefetch-io/prefetch-rust prefetch-sdk
```
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-php"><img align="right" src="https://img.shields.io/badge/PHP-1A0618?style=for-the-badge&logo=php&logoColor=F7B00A" alt="PHP"></a>

**[prefetch-php](https://github.com/Prefetch-io/prefetch-php)** · PHP 8.1+ client with Composer autoloading
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-scrapy"><img align="right" src="https://img.shields.io/badge/Scrapy-1A0618?style=for-the-badge&logo=scrapy&logoColor=F7B00A" alt="Scrapy"></a>

**[prefetch-scrapy](https://github.com/Prefetch-io/prefetch-scrapy)** · Downloader middleware: fetch hard pages through Prefetch, keep your selectors
<br clear="right"/>

<a href="https://github.com/Prefetch-io/prefetch-cli"><img align="right" src="https://img.shields.io/badge/CLI-1A0618?style=for-the-badge&logo=gnubash&logoColor=F7B00A" alt="CLI"></a>

**[prefetch-cli](https://github.com/Prefetch-io/prefetch-cli)** · Markdown, brand data, and search results in your shell or CI job
<br clear="right"/>

## Who builds with Prefetch

- **AI agents and receptionists** that need to read a business's website before the first call
- **CRMs and sales tools** that turn a company name into a logo, domain, and profile
- **Research and monitoring teams** that track competitors' pricing and product pages

---

<div align="center">

**Web data and company intelligence for developers.**

[Get an API key](https://prefetch.io/dashboard) · [Read the docs](https://docs.prefetch.io) · [Connect with MCP](https://docs.prefetch.io/mcp/overview)

Found a bug? Open an issue in the relevant repository with a small example and your request ID. Keep API keys and private data out of reports.

</div>
