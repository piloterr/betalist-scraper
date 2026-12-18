<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="BetaList Scraper API by Piloterr – scrape BetaList data as JSON" width="100%"></a>
</p>

# BetaList Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr BetaList Scraper API** lets you extract public data from BetaList as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **BetaList Search API** — Search BetaList startups by keyword or open a listing page.
- **BetaList Startup API** — Get one BetaList startup, including its pitch, makers, and topics.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [BetaList Search API](#betalist-search-api) | `/v2/betalist/search` | 100 | Search BetaList startups by keyword or open a listing page. |
| [BetaList Startup API](#betalist-startup-api) | `/v2/betalist/startup` | 100 | Get one BetaList startup, including its pitch, makers, and topics. |

## Table of contents

- [How it works](#how-it-works)
- [BetaList Search API](#betalist-search-api)
- [BetaList Startup API](#betalist-startup-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## BetaList Search API

Search BetaList startups by keyword or open a listing page.

`GET | POST https://api.piloterr.com/v2/betalist/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword or a BetaList listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/betalist/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "ai",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BetalistSearch = {
  results?: {
    url?: string;
    name?: string;
    slug?: string;
    tagline?: string;
    logo_url?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "ai",
});

const response = await fetch(`https://api.piloterr.com/v2/betalist/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BetalistSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/betalist/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "ai"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://betalist.com/startups/viral-video-ai",
      "name": "Viral Video AI",
      "slug": "viral-video-ai",
      "tagline": "Free AI video generator for TikTok, Instagram, and YouTube Shorts",
      "logo_url": "https://resize.imagekit.co/9V7n_6lj9He6auVVvmALbFgh-ce6A3Ds9jdVQQyvjd4/s:48:48/dpr:2/plain/s3://betalist-production/x4cyrm1kt35uemmaf30wm…"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 60,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].slug` | string |  |
| `results[].tagline` | string |  |
| `results[].logo_url` | string |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## BetaList Startup API

Get one BetaList startup, including its pitch, makers, and topics.

`GET | POST https://api.piloterr.com/v2/betalist/startup` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A BetaList startup slug or profile URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/betalist/startup",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "batchdata",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BetalistStartup = {
  id?: number;
  url?: string;
  name?: string;
  slug?: string;
  makers?: {
    name?: string;
    profile_url?: string;
  }[];
  topics?: {
    url?: string;
    name?: string;
    slug?: string;
    emoji?: string;
  }[];
  tagline?: string;
  logo_url?: string;
  visit_url?: string;
  description?: string;
  featured_on?: string;
};

const params = new URLSearchParams({
  "query": "batchdata",
});

const response = await fetch(`https://api.piloterr.com/v2/betalist/startup?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BetalistStartup;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/betalist/startup
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "batchdata"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 203311,
  "url": "https://betalist.com/startups/batchdata",
  "name": "BatchData",
  "slug": "batchdata",
  "makers": [
    {
      "name": "Ivo Draginov",
      "profile_url": "example"
    }
  ],
  "topics": [
    {
      "url": "https://betalist.com/browse/industrial/real-estate",
      "name": "Real Estate",
      "slug": "real-estate",
      "emoji": "🏘"
    }
  ],
  "tagline": "Property data APIs, skip tracing, and a hosted MCP server",
  "logo_url": "https://resize.imagekit.co/OVyEdoI7IjzHVMfWzrfo9UQDjCk435euYdPYrDDn8Xg/s:80:80/dpr:2/plain/s3://betalist-production/25wadtueuvcnuyara3ht5…",
  "visit_url": "https://betalist.com/startups/batchdata/visit",
  "description": "BatchData is an API-first U.S. real estate data platform. Developers, proptech teams, lenders, insurers, investors, and home services com…",
  "featured_on": "2026-12-12"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer |  |
| `url` | string |  |
| `name` | string |  |
| `slug` | string |  |
| `makers[]` | object[] |  |
| `makers[].name` | string |  |
| `makers[].profile_url` | string |  |
| `topics[]` | object[] |  |
| `topics[].url` | string |  |
| `topics[].name` | string |  |
| `topics[].slug` | string |  |
| `topics[].emoji` | string |  |
| `tagline` | string |  |
| `logo_url` | string |  |
| `visit_url` | string |  |
| `description` | string |  |
| `featured_on` | string |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Search | Startup |
|---|---|---|
| cURL (Bash) | [`search`](examples/curl/search.sh) | [`startup`](examples/curl/startup.sh) |
| PHP | [`search`](examples/php/search.php) | [`startup`](examples/php/startup.php) |
| C# | [`search`](examples/csharp/Search.cs) | [`startup`](examples/csharp/Startup.cs) |
| Go | [`search`](examples/go/search.go) | [`startup`](examples/go/startup.go) |
| Java | [`search`](examples/java/SearchExample.java) | [`startup`](examples/java/StartupExample.java) |
| Ruby | [`search`](examples/ruby/search.rb) | [`startup`](examples/ruby/startup.rb) |
| Node.js | [`search`](examples/nodejs/search.mjs) | [`startup`](examples/nodejs/startup.mjs) |

## Practical use cases

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — BetaList plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape BetaList?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/betalist/search` **100**, `/v2/betalist/startup` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the BetaList API return?

Each endpoint returns structured JSON: **BetaList Search** — `results[]`, `results[].url`, `results[].name`, `results[].slug`, `results[].tagline`, `results[].logo_url`; **BetaList Startup** — `id`, `url`, `name`, `slug`, `makers[]`, `makers[].name`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [DevHunt Scraper API](https://github.com/piloterr/devhunt-scraper)
- [Fazier Scraper API](https://github.com/piloterr/fazier-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [Microlaunch Scraper API](https://github.com/piloterr/microlaunch-scraper)
- [OpenHunts Scraper API](https://github.com/piloterr/openhunts-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>BetaList is a trademark of its respective owner. This repository is not affiliated with or endorsed by BetaList. Examples are released under the MIT license.</sub>
