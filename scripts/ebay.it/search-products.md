# Search eBay.it products

Automatically search eBay.it products on ebay.it. Searches ebay.it and returns one page of listings, with prices in euros. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free shipping, fast delivery, returns, item location, category, deals, and sort by price plus shipping, end time, newest or distance. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), struck-through price, coupon price, shipping price and delivery line, stock line, condition, seller type, seller name and feedback, the product's stars and rating count when the card shows them, auction bids and time left, badges, picture, and whether eBay marks it as an ad. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. Texts are in Italian.

- Site: ebay.it
- Address: `reduck/ebay.it/search-products`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.it/search-products
```

## Input

- `query` (string, required): Search keywords, for example "iphone 15".
- `page` (integer, optional): Result page, as eBay numbers it. has_next_page says when to stop.
- `sort` (string, optional): eBay's sort options: best match (Più rilevanti), ending soonest, newly listed, lowest or highest price including shipping, nearest first.
- `deals` (boolean, optional): Only eBay's deals and special offers.
- `country` (string, optional): A country code (DE) to deliver to, for delivery to another country than Italy, among the countries of eBay's ship-to picker. Omit for the place eBay picks for the browser.
- `perPage` (integer, optional): Listings per page: eBay offers 60, 120 or 240.
- `zipCode` (string, optional): A postcode to deliver to, in Italy unless country names another country (20121), set as eBay's ship-to picker sets it. Omit for the place eBay picks for the browser.
- `category` (string, optional): An eBay category id to search in, as in the link of a category (ebay.it/sch/<id>/i.html), for example 9355 for mobile phones. Omit to search all categories.
- `maxPrice` (number, optional): Highest price, in euros.
- `minPrice` (number, optional): Lowest price, in euros.
- `condition` (array, optional): Keep only these conditions, as eBay's Condizione filter offers them: new (Nuovo), new_other (Nuovo: altro), refurbished_excellent, refurbished_very_good and refurbished_good (Ricondizionato), used (Usato), for_parts (Per ricambi o non funzionante), not_specified. Omit for any condition.
- `brandOutlet` (boolean, optional): Only Brand Outlet listings.
- `freeReturns` (boolean, optional): Only listings with free returns (Restituzioni gratuite).
- `buyingFormat` (string, optional): eBay's buying format filter: all (Tutto), auction (Asta), buy_it_now (Compralo Subito), accepts_offers (Proposta d'acquisto).
- `fastDelivery` (boolean, optional): Only listings delivered in 1 to 3 days (Consegna in 1-3 giorni).
- `freeShipping` (boolean, optional): Only listings with free shipping (Spedizione gratis).
- `itemLocation` (string, optional): Where the items are (Provenienza): eBay's default, Italy only, the European Union, continental Europe, or worldwide.
- `returnsAccepted` (boolean, optional): Only listings that accept returns.
- `authorizedSeller` (boolean, optional): Only authorized sellers.

## Output

- `page` (integer, required)
- `items` (array, required): Listings that match the query, in page order, sponsored ones included.
- `query` (string, required)
- `related` (array, required): Listings eBay adds below the matches when they run out. They are not matches for the query.
- `currency` (string, required): EUR: every price of this result is in euros.
- `has_next_page` (boolean, required)
- `url` (string, optional): The search page on ebay.it with these filters.
- `total` (integer | null, optional): The number in that heading (a lower bound when it says Più di).
- `ships_to` (string | null, optional): The place eBay's header names for delivery, as written (Italia, 20121 or Germania, 10115): every delivery line of the result is for that place. Null when the header names none.
- `total_text` (string | null, optional): eBay's count heading as written, for example Più di 8.500 risultati per iphone 15.
- `empty_reason` (string | null, optional): eBay's notice when it shows no result and says why; null otherwise.

## FAQ

### What does "Search eBay.it products" do?

Searches ebay.it and returns one page of listings, with prices in euros. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free shipping, fast delivery, returns, item location, category, deals, and sort by price plus shipping, end time, newest or distance. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), struck-through price, coupon price, shipping price and delivery line, stock line, condition, seller type, seller name and feedback, the product's stars and rating count when the card shows them, auction bids and time left, badges, picture, and whether eBay marks it as an ad. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. Texts are in Italian.

### How do I automatically search eBay.it products on ebay.it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/search-products

### Is there a ebay.it API to search eBay.it products?

You do not need one. "Search eBay.it products" drives the real ebay.it pages in a browser, so it works whether or not ebay.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, deals, country, perPage, zipCode, category, maxPrice, minPrice, condition, brandOutlet, freeReturns, buyingFormat, fastDelivery, freeShipping, itemLocation, returnsAccepted, authorizedSeller.

### What does it return?

It returns url, page, items, query, total, related, currency, ships_to, total_text, empty_reason, has_next_page.

### Do I need to be logged in to ebay.it?

No. It only uses pages of ebay.it that are reachable without signing in.

### Does it change anything on ebay.it, or only read data?

It only reads. It looks things up on ebay.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.it/search-products
