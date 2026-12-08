# Search eBay.de products

Automatically search eBay.de products on ebay.de. Searches ebay.de and returns one page of listings, with all prices in euros. It takes the filters and sorts of eBay's results page: condition, buying format (auction or Buy It Now), price range, free shipping, fast delivery, returns, item location, category, deals, and sort by price plus shipping, end time, newest or distance. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, shipping cost, condition, seller type, seller name, auction bids and time left, badges, picture, and whether eBay marks it as an ad. The seller name is null when the page does not give it. The seller feedback is given only when the card shows it. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. Run it on a cloud browser with country DE. On that setup, 7 of 19 runs passed in our December 2026 tests: the others failed because eBay refused the browser. When a run fails with an eBay refusal, run it again: each run gets a new browser. On a cloud browser with no country, 0 of 9 runs passed. On a paired device, all runs passed.

- Site: ebay.de
- Address: `reduck/ebay.de/search-products`
- Updated: 2026-12-07 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/search-products
```

## Input

- `query` (string, required): Search keywords, for example "sony wf-c710n".
- `page` (integer, optional): Result page, as eBay numbers it. has_next_page says when to stop.
- `sort` (string, optional): eBay's sort options: best match (Beste Ergebnisse), ending soonest (Bald endend), newly listed (Neu eingestellt), lowest or highest price including shipping, nearest first (In meiner Nähe zuerst).
- `deals` (boolean, optional): Only eBay's deals and special offers (Deals & Sonderangebote).
- `perPage` (integer, optional): Listings per page: eBay offers 60, 120 or 240.
- `category` (string, optional): An eBay category id to search in, as in the link of a category (ebay.de/sch/<id>/i.html), for example 139971 for video game consoles. Omit to search all categories.
- `maxPrice` (number, optional): Highest price, in euros.
- `minPrice` (number, optional): Lowest price, in euros.
- `condition` (array, optional): Keep only these conditions, as eBay's Zustand filter offers them: new (Neu), new_other (Neu: Sonstige), refurbished_excellent, refurbished_very_good and refurbished_good (Hervorragend, Sehr gut, Gut - Refurbished), used (Gebraucht), for_parts (Als Ersatzteil / defekt), not_specified (Keine Angabe). Omit for any condition.
- `brandOutlet` (boolean, optional): Only Brand Outlet listings (Marken Outlet).
- `freeReturns` (boolean, optional): Only listings with free returns (Kostenloser Rückversand).
- `buyingFormat` (string, optional): eBay's buying format filter: all, auction (Auktion), buy_it_now (Sofort-Kaufen), accepts_offers (Mit Preisvorschlag).
- `fastDelivery` (boolean, optional): Only listings delivered in 1 to 3 days (Zustellung in 1-3 Tagen).
- `freeShipping` (boolean, optional): Only listings with free shipping (Kostenloser Versand).
- `itemLocation` (string, optional): Where the items are: eBay's default (Standard), Germany only, the European Union, continental Europe, or worldwide.
- `returnsAccepted` (boolean, optional): Only listings that accept returns (Rücknahme akzeptiert).
- `authorizedSeller` (boolean, optional): Only authorized sellers (Autorisierter Händler).

## Output

- `page` (integer, required)
- `items` (array, required): Listings that match the query, in page order, sponsored ones included.
- `query` (string, required)
- `related` (array, required): Listings eBay adds below the matches when they run out. They are not matches for the query.
- `currency` (string, required): EUR: every price of this result is in euros.
- `has_next_page` (boolean, required)
- `url` (string, optional): The search page on ebay.de with these filters.
- `total` (integer | null, optional): The number in that heading (a lower bound when it ends with +).
- `total_text` (string | null, optional): eBay's count heading as written, for example 87 Ergebnisse für sony wf-c710n.
- `empty_reason` (string | null, optional): eBay's notice when it shows no result and says why; null otherwise.

## FAQ

### What does "Search eBay.de products" do?

Searches ebay.de and returns one page of listings, with all prices in euros. It takes the filters and sorts of eBay's results page: condition, buying format (auction or Buy It Now), price range, free shipping, fast delivery, returns, item location, category, deals, and sort by price plus shipping, end time, newest or distance. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, shipping cost, condition, seller type, seller name, auction bids and time left, badges, picture, and whether eBay marks it as an ad. The seller name is null when the page does not give it. The seller feedback is given only when the card shows it. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. Run it on a cloud browser with country DE. On that setup, 7 of 19 runs passed in our December 2026 tests: the others failed because eBay refused the browser. When a run fails with an eBay refusal, run it again: each run gets a new browser. On a cloud browser with no country, 0 of 9 runs passed. On a paired device, all runs passed.

### How do I automatically search eBay.de products on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/search-products

### Is there a ebay.de API to search eBay.de products?

You do not need one. "Search eBay.de products" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, deals, perPage, category, maxPrice, minPrice, condition, brandOutlet, freeReturns, buyingFormat, fastDelivery, freeShipping, itemLocation, returnsAccepted, authorizedSeller.

### What does it return?

It returns url, page, items, query, total, related, currency, total_text, empty_reason, has_next_page.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It only reads. It looks things up on ebay.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/search-products
