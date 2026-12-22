# Search eBay UK products

Automatically search eBay UK products on ebay.co.uk. Searches ebay.co.uk and returns one page of listings, with prices in pounds. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free postage, returns, authorised sellers, item location, category and deals, and sort by price plus postage, ending soonest, newly listed or nearest, and the place to deliver to (a postcode, a country) as eBay's delivery picker takes it. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, delivery line with its price (0 when free) and date, availability (the stock line, else the delivery line), condition as the card writes it, the product's stars and rating count when the card shows them, the seller's name and feedback, auction bids and time left, the country of an item abroad, badges, picture, and whether eBay marks it as an ad. ships_to names the place the delivery lines are for; without a place, it is the one eBay picks. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. When eBay refuses the browser, the run fails with cause blocked.

- Site: ebay.co.uk
- Address: `reduck/ebay.co.uk/search-products`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/search-products
```

## Input

- `query` (string, required): Search keywords, for example "sony wh-1000xm5".
- `page` (integer, optional): Result page, as eBay numbers it. has_next_page says when to stop.
- `sort` (string, optional): eBay's sort options: best match, ending soonest, newly listed, lowest or highest price plus postage, nearest first.
- `deals` (boolean, optional): Only eBay's deals and savings.
- `country` (string, optional): The ISO code of the country to deliver to (for example NL), among the countries of eBay's delivery picker. Omit for the United Kingdom, or the place eBay picks.
- `perPage` (integer, optional): Listings per page: eBay offers 60, 120 or 240.
- `zipCode` (string, optional): The postcode to price delivery to, for example SW1A 1AA (a UK postcode, or one of the country given in country). Omit for the place eBay picks.
- `category` (string, optional): An eBay category id to search in, as in the link of a category (ebay.co.uk/sch/<id>/i.html). Omit to search all categories.
- `maxPrice` (number, optional): Highest price, in pounds.
- `minPrice` (number, optional): Lowest price, in pounds.
- `condition` (array, optional): Keep only these conditions, as eBay's Condition filter offers them. Omit for any condition.
- `freeReturns` (boolean, optional): Only listings with free returns.
- `buyingFormat` (string, optional): eBay's buying format filter.
- `freeShipping` (boolean, optional): Only listings with free postage.
- `itemLocation` (string, optional): Where the items are: eBay's default, UK only, the European Union, or worldwide.
- `returnsAccepted` (boolean, optional): Only listings that accept returns.
- `authorizedSeller` (boolean, optional): Only authorised sellers.

## Output

- `page` (integer, required)
- `items` (array, required): Listings that match the query, in page order, sponsored ones included.
- `query` (string, required)
- `related` (array, required): Listings eBay adds below the matches when they run out. They are not matches for the query.
- `currency` (string, required): GBP: every price of this result is in pounds.
- `has_next_page` (boolean, required)
- `url` (string, optional): The search page on ebay.co.uk with these filters.
- `total` (integer | null, optional): The number in that heading (a lower bound when it ends in +).
- `ships_to` (string | null, optional): The place eBay names for the delivery lines, as written: its picker's line (Postage to M11AE), else, for a country with no postcode, the country its picker shows (Netherlands - NLD). Null when eBay names none.
- `total_text` (string | null, optional): eBay's count heading as written, for example 26,000+ results for iphone 15.
- `empty_reason` (string | null, optional): eBay's notice when it shows no result and says why; null otherwise.

## FAQ

### What does "Search eBay UK products" do?

Searches ebay.co.uk and returns one page of listings, with prices in pounds. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free postage, returns, authorised sellers, item location, category and deals, and sort by price plus postage, ending soonest, newly listed or nearest, and the place to deliver to (a postcode, a country) as eBay's delivery picker takes it. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, delivery line with its price (0 when free) and date, availability (the stock line, else the delivery line), condition as the card writes it, the product's stars and rating count when the card shows them, the seller's name and feedback, auction bids and time left, the country of an item abroad, badges, picture, and whether eBay marks it as an ad. ships_to names the place the delivery lines are for; without a place, it is the one eBay picks. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. When eBay refuses the browser, the run fails with cause blocked.

### How do I automatically search eBay UK products on ebay.co.uk?

Ask an AI agent connected to Reduck to run reduck/ebay.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/search-products

### Is there a ebay.co.uk API to search eBay UK products?

You do not need one. "Search eBay UK products" drives the real ebay.co.uk pages in a browser, so it works whether or not ebay.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, deals, country, perPage, zipCode, category, maxPrice, minPrice, condition, freeReturns, buyingFormat, freeShipping, itemLocation, returnsAccepted, authorizedSeller.

### What does it return?

It returns url, page, items, query, total, related, currency, ships_to, total_text, empty_reason, has_next_page.

### Do I need to be logged in to ebay.co.uk?

No. It only uses pages of ebay.co.uk that are reachable without signing in.

### Does it change anything on ebay.co.uk, or only read data?

It only reads. It looks things up on ebay.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.co.uk/search-products
