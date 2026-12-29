# EktaSearch

![License: Private](https://img.shields.io/badge/license-private-lightgrey?style=flat-square) ![Status: Active](https://img.shields.io/badge/status-active-brightgreen?style=flat-square) ![Source: Private](https://img.shields.io/badge/source-private-informational?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22-5FA04E?logo=nodedotjs&logoColor=white&style=flat-square) ![Preact](https://img.shields.io/badge/Preact-11-673AB8?logo=preact&logoColor=white&style=flat-square) ![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white&style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white&style=flat-square) ![Redis](https://img.shields.io/badge/Redis-queues-DC382D?logo=redis&logoColor=white&style=flat-square) ![Meilisearch](https://img.shields.io/badge/Meilisearch-search-FF5AAF?style=flat-square) ![BullMQ](https://img.shields.io/badge/BullMQ-jobs-FF6B35?style=flat-square) ![WebAuthn](https://img.shields.io/badge/WebAuthn-passkeys-4B32C3?style=flat-square)

**One search. Thirty-five tech shops. Real listed prices.**

EktaSearch is a product-price search site built for shoppers in Bangladesh. You type a product name once, and you see what the major tech shops list for it side by side: the shop, the price in taka, the stock status, and a direct link to the original product page. No thirty tabs. No guessing which shop is cheapest.

Prices and stock are never invented. If a shop does not list a price or does not say whether an item is in stock, EktaSearch says so plainly.

> This is a public project overview. The source code is private and not open for reuse.

## What it does

- **Compare 35 shops at once.** Search for a laptop, GPU, monitor, or cable and compare listings from 35 configured Bangladesh tech shops in one view. Filter by shop, price, or stock, and sort by price with unpriced items at the bottom.
- **Browse a full catalog.** A hardware and electronics taxonomy runs from components and laptops to monitors, power gear, and appliances.
- **Build a PC.** Pick parts from real listings. The builder verifies CPU socket fit, motherboard memory type, and power-supply headroom, tracks your total, and creates shareable build links.
- **Use the community.** A forum for builds, price drops, shop reviews, and questions, with profiles, attachments, voting, reporting, and moderation tools.
- **Message privately.** Direct messages are end-to-end encrypted in the browser, and the server only holds ciphertext.
- **Sign in easily and safely.** Password accounts and passkeys, with sessions, rate limits, and optional bot checks for new accounts.

## The pipeline

Search does not wait for shops to answer. A background system crawls each shop's category pages, extracts products, and saves them to a database. An indexer copies that catalog into a search index. When you search, results come from the index in milliseconds, and the browser handles filters, sorting, and paging. When the index has no match, the app falls back to a built-in sample catalog so the page still works.

## The hard engineering

Most of the work is not the page. It is making 35 messy, hostile, fast-changing shop sites produce one clean, fast, trustworthy catalog, and then keeping user accounts and private messages safe.

| Challenge | What it took |
|---|---|
| **35 different shops, many hostile** | Each shop is crawled on its own job queue. Some answer over HTTP/2. Some show anti-bot challenge pages or throttle bursts of requests. The crawler detects blocks and throttles, retries with controlled pacing, and records every crawl outcome, including honest "no results" cases. |
| **Rate control that adapts per shop** | A per-shop pacing algorithm slows down when a shop pushes back and recovers only after a run of clean responses. Pacing state is shared through Redis, so several worker processes agree on the same limits without hammering the database. |
| **Parsing without a new scraper per shop** | Two extraction adapters cover everything: one reads HTML pages (structured product data first, then product cards with traps like struck-out prices and discount badges), the other reads JSON shop APIs with configurable field paths. Shop behavior is declarative config, not custom code. |
| **One real product across all shops** | The same GPU listed by ten shops becomes one canonical listing. Product names are normalized by removing brand and spec noise, and the search index enforces one listing per canonical product. |
| **Search that stays fast** | Results come from an index, never a live shop request. The browser fetches results in chunks, deduplicates hits, cancels stale requests while typing, and caches recent answers. Large result lists are rendered with a windowed list so thousands of rows scroll smoothly. |
| **Authentication built for real attacks** | Passwords use Argon2id with tuned memory and time cost, an optional server-side pepper, and automatic rehashing on login. Sign-in errors are uniform and unknown accounts are checked against a dummy hash to prevent account enumeration and timing leaks. Sessions are stored as hashes, expire on idle and absolute limits, and state-changing requests are checked against their origin. |
| **Passkeys** | Discoverable passkeys are supported with single-use, short-lived challenges, origin validation, and credential counters. |
| **End-to-end encrypted messages** | Each user gets a browser-held key pair. A per-conversation key is derived from both users' keys, and messages are encrypted and authenticated in the browser. Keys stay in the browser, and live message delivery uses a stream of server-sent events. |
| **Safe images from untrusted shops** | Product images are fetched through a proxy that resolves hostnames, blocks private and loopback addresses, caps size, limits redirects, validates image types, and caches files on disk. |
| **Fast delivery on slow connections** | Build output ships precompressed, hashed assets get long-lived immutable caching, responses carry validators for conditional requests, and the entry page sends early preload hints for reverse proxies. |
| **Operable, testable system** | Postgres schema migrations, Redis-backed job queues, a separate indexing step with incremental checkpoints, Docker deployment, and automated tests for search, extraction, auth, messaging, forum, and helper logic. |

## Stack

A single Node.js server serves the app and its JSON APIs. The interface is a Preact app with signals, built by Vite. Crawling and jobs run on BullMQ and Redis. Data lives in Postgres, and search runs on Meilisearch. Password hashing uses native Argon2, passkeys use the WebAuthn server library, and page extraction uses a server-side HTML parser.

## The idea

Bangladesh has a strong market of computer and electronics shops, but prices live in many places and change often. EktaSearch exists to make one honest, fast comparison point: real listings, clear prices, visible uncertainty, and a direct path back to the shop. The same catalog then powers the PC builder and the community, so the same data helps at every step from research to build.

**EktaSearch** — search once, compare fairly, buy where it makes sense.
