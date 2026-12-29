# EktaSearch

**One search. Thirty-five tech shops. Real listed prices.**

EktaSearch is a product-price search site built for shoppers in Bangladesh. You type a product name once, and you see what the major tech shops list for it side by side: the shop, the price in taka, the stock status, and a direct link to the original product page. No thirty tabs. No guessing which shop is cheapest.

Prices and stock are never invented. If a shop does not list a price or does not say whether an item is in stock, EktaSearch says so plainly.

> This is a public project overview. The source code is private and not open for reuse.

## What you can do

- **Compare across 35 shops.** Search for a laptop, GPU, monitor, or cable and compare listings from 35 configured Bangladesh tech shops in one view.
- **Filter and sort the way you think.** Narrow by shop, price range, or stock, and sort by price. Unpriced listings drop to the bottom instead of pretending to be free.
- **Browse by category.** Move through a full hardware and electronics taxonomy, from components and laptops to monitors, power gear, and appliances.
- **Build a PC.** Pick parts slot by slot from real catalog listings. The builder checks CPU socket fit, motherboard memory type, and power-supply headroom, tracks your total in one place, and gives you a shareable build link.
- **Join the community.** A forum for builds, price-drop reports, shop reviews, and hardware questions, with profiles, attachments, voting, and reporting.
- **Message other users privately.** Direct messages are end-to-end encrypted in the browser. Only you and the person you talk to can read them.
- **Sign in your way.** Password accounts or passkeys, with sessions that stay out of your way.

## How it works

Search does not wait for 35 shops to answer. A background crawl system visits the shops on its own schedule, reads their category pages, and stores every product in a database. That catalog is then indexed for fast search. When you search, the result comes from that index in milliseconds, and your browser handles the filtering, sorting, and paging.

Because crawling is separate, searches stay fast even when a shop is slow or down. When the index has no match, the app falls back to a small built-in sample catalog so the page still works.

## What makes it interesting

| Area | What is unusual about it |
|---|---|
| **Polite crawling** | Each shop is crawled on its own queue. When a shop starts throttling, the crawler automatically slows itself down and creeps back up after things settle, so a busy shop is not hammered. |
| **Two ways to read a shop** | Some shops render products as HTML cards, others expose a JSON API. EktaSearch uses one of two readers per shop, driven by declarative config, so a new shop rarely needs new code. |
| **One product, many shops** | The same GPU listed by ten shops becomes one canonical listing. Brand and spec noise is stripped from product names so comparisons do not repeat the same model. |
| **Protected images** | Shop images are fetched through a safety-checked proxy that refuses private network addresses, caps size, and caches images locally. |
| **Encrypted messaging** | Each user gets a browser-held key pair. Conversation keys are derived per chat, and only the two participants can decrypt messages. The server stores ciphertext. |
| **Long result lists** | Large result sets are rendered with a windowed list, so thousands of rows scroll smoothly without slowing the page. |
| **Fast first paint** | The app ships precompressed assets, long-lived caching for versioned files, and early hints so pages load quickly on slow connections. |
| **Quiet security** | Passkey and password logins return the same error for every failure, so attackers cannot tell which accounts exist. |

## The idea

Bangladesh has a strong market of computer and electronics shops, but prices live in many places and change often. EktaSearch exists to make one honest, fast comparison point: real listings, clear prices, visible uncertainty, and a direct path back to the shop. The same catalog then powers the PC builder and the community, so the same data helps at every step from research to build.

**EktaSearch** — search once, compare fairly, buy where it makes sense.
