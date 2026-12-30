<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=speedrun-scraper"><img src="images/banner.png" alt="Speedrun Scraper API by Piloterr – scrape Speedrun data as JSON" width="100%"></a>
</p>

# Speedrun Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Speedrun Scraper API** lets you extract public data from Speedrun as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Speedrun Product API** — Read one game on Speedrun.com from its URL, abbreviation or id: release date, platforms, cover and Discord, to fill in a game profile.
- **Speedrun Search API** — Search games on Speedrun.com, the speedrunning leaderboard site, by name: release dates and platforms.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Speedrun Product API](#speedrun-product-api) | `/v2/speedrun/product` | 100 | Read one game on Speedrun.com from its URL, abbreviation or id |
| [Speedrun Search API](#speedrun-search-api) | `/v2/speedrun/search` | 100 | Search games on Speedrun.com, the speedrunning leaderboard site, by name |

## Table of contents

- [How it works](#how-it-works)
- [Speedrun Product API](#speedrun-product-api)
- [Speedrun Search API](#speedrun-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Speedrun Product API

Read one game on Speedrun.com from its URL, abbreviation or id: release date, platforms, cover and Discord, to fill in a game profile.

`GET | POST https://api.piloterr.com/v2/speedrun/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A speedrun.com game URL, the game abbreviation, or the game id. Capital letters are accepted. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/speedrun/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.speedrun.com/celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SpeedrunProduct = {
  id?: string;
  url?: string;
  image?: string;
  title?: string;
  created?: string;
  discord?: string;
  romhack?: boolean;
  platforms?: string[];
  abbreviation?: string;
  release_date?: string;
  release_year?: number;
  boost_received?: number;
};

const params = new URLSearchParams({
  "query": "https://www.speedrun.com/celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/speedrun/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SpeedrunProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/speedrun/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.speedrun.com/celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "o1y9j9v6",
  "url": "https://www.speedrun.com/celeste",
  "image": "https://www.speedrun.com/static/game/o1y9j9v6/cover?v=9003452",
  "title": "Celeste",
  "created": "2018-01-15T20:23:45Z",
  "discord": "https://discord.gg/XYBb8ja",
  "romhack": false,
  "platforms": [
    "PlayStation 4",
    "Xbox One"
  ],
  "abbreviation": "celeste",
  "release_date": "2018-01-25",
  "release_year": 2018,
  "boost_received": 68
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Speedrun.com game id. |
| `url` | string | Game page on speedrun.com. |
| `image` | string | Cover or logo image URL. |
| `title` | string | International name of the game. |
| `created` | string | When the game was added to speedrun.com, ISO 8601. |
| `discord` | string | Community Discord invite, or null. |
| `romhack` | boolean | True when the site marks the game as a ROM hack. |
| `platforms` | string[] | Platform names listed for the game. |
| `abbreviation` | string | Short name used in the game URL. |
| `release_date` | string | Release date of the game, YYYY-MM-DD. |
| `release_year` | integer | Release year of the game. |
| `boost_received` | integer | Boost count of the game on speedrun.com. |

## Speedrun Search API

Search games on Speedrun.com, the speedrunning leaderboard site, by name: release dates and platforms.

`GET | POST https://api.piloterr.com/v2/speedrun/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A game name, or a speedrun.com/games URL that carries a name value. |
| `page` | number | — | Result page of up to 20 games, starting at 1. A value of 2 or more replaces the page written in a URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/speedrun/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SpeedrunSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    title?: string;
    created?: string;
    discord?: string;
    romhack?: boolean;
    platforms?: string[];
    abbreviation?: string;
    release_date?: string;
    release_year?: number;
    boost_received?: number;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/speedrun/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SpeedrunSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/speedrun/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "o1y9j9v6",
      "url": "https://www.speedrun.com/celeste",
      "image": "https://www.speedrun.com/static/game/o1y9j9v6/cover?v=9003452",
      "title": "Celeste",
      "created": "2018-01-15T20:23:45Z",
      "discord": "https://discord.gg/XYBb8ja",
      "romhack": false,
      "platforms": [
        "PlayStation 4",
        "Xbox One"
      ],
      "abbreviation": "celeste",
      "release_date": "2018-01-25",
      "release_year": 2018,
      "boost_received": 68
    },
    {
      "id": "3dxy05v6",
      "url": "https://www.speedrun.com/celeste64",
      "image": "https://www.speedrun.com/static/game/3dxy05v6/cover?v=7bc150d",
      "title": "Celeste 64",
      "created": "2024-01-30T21:32:20Z",
      "discord": "https://discord.gg/9Dm3NCS",
      "romhack": false,
      "platforms": [
        "PC",
        "Linux"
      ],
      "abbreviation": "celeste64",
      "release_date": "2024-01-29",
      "release_year": 2024,
      "boost_received": 0
    }
  ],
  "pagination": {
    "next": "https://www.speedrun.com/games?name=celeste&page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Games: id, title, url, abbreviation, release_date, release_year, romhack, image, platforms, discord, created, boost_received. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].title` | string |  |
| `results[].created` | string |  |
| `results[].discord` | string |  |
| `results[].romhack` | boolean |  |
| `results[].platforms` | string[] |  |
| `results[].abbreviation` | string |  |
| `results[].release_date` | string |  |
| `results[].release_year` | integer |  |
| `results[].boost_received` | integer |  |
| `pagination` | object | page, per_page (games on this page), next (URL of the following page or null); total_results and total_pages are null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Speedrun plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Speedrun?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/speedrun/product` **100**, `/v2/speedrun/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper) for plans.

### What data does the Speedrun API return?

Each endpoint returns structured JSON: **Speedrun Product** — `id`, `url`, `image`, `title`, `created`, `discord`; **Speedrun Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].title`, `results[].created`.

### How do I paginate Speedrun results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=speedrun-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=speedrun-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=speedrun-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Speedrun is a trademark of its respective owner. This repository is not affiliated with or endorsed by Speedrun. Examples are released under the MIT license.</sub>
