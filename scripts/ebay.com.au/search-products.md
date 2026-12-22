# Search eBay Australia products

Automatically search eBay Australia products on ebay.com.au. Searches ebay.com.au and returns one page of listings, with prices in Australian dollars. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free postage, returns, authorised sellers, item location, category and deals, and sort by price plus postage, ending soonest, newly listed or nearest. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, delivery line with its price (0 when free), availability (the stock line, else the delivery line), condition as the card writes it, the product's stars and rating count when the card shows them, the seller's name and feedback, auction bids and time left, the country of an item abroad, badges, picture, and whether eBay marks it as an ad. Delivery is priced to Sydney (postcode 2000), as eBay's postage picker sets it. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. When eBay refuses the browser, the run fails with cause blocked.

- Site: ebay.com.au
- Address: `reduck/ebay.com.au/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/search-products
```

## Input

- `query` (string, required): Search keywords, for example "iphone 15".
- `page` (integer, optional): Result page, as eBay numbers it. has_next_page says when to stop.
- `sort` (string, optional): eBay's sort options: best match, ending soonest, newly listed, lowest or highest price plus postage, nearest first.
- `deals` (boolean, optional): Only eBay's deals and savings.
- `perPage` (integer, optional): Listings per page: eBay offers 60, 120 or 240.
- `category` (string, optional): An eBay category id to search in, as in the link of a category (ebay.com.au/sch/<id>/i.html). Omit to search all categories.
- `maxPrice` (number, optional): Highest price, in Australian dollars.
- `minPrice` (number, optional): Lowest price, in Australian dollars.
- `condition` (array, optional): Keep only these conditions, as eBay's Condition filter offers them. Omit for any condition.
- `freeReturns` (boolean, optional): Only listings with free returns.
- `buyingFormat` (string, optional): eBay's buying format filter.
- `freeShipping` (boolean, optional): Only listings with free postage.
- `itemLocation` (string, optional): Where the items are: eBay's default, Australia only, or worldwide.
- `returnsAccepted` (boolean, optional): Only listings that accept returns.
- `authorizedSeller` (boolean, optional): Only authorised sellers.

## Output

- `page` (integer, required)
- `items` (array, required): Listings that match the query, in page order, sponsored ones included.
- `query` (string, required)
- `related` (array, required): Listings eBay adds below the matches when they run out. They are not matches for the query.
- `currency` (string, required): AUD: every price of this result is in Australian dollars.
- `has_next_page` (boolean, required)
- `url` (string, optional): The search page on ebay.com.au with these filters.
- `total` (integer | null, optional): The number in that heading (a lower bound when it ends in +).
- `total_text` (string | null, optional): eBay's count heading as written, for example 8,600+ results for iphone 15.
- `empty_reason` (string | null, optional): eBay's notice when it shows no result and says why; null otherwise.

## FAQ

### What does "Search eBay Australia products" do?

Searches ebay.com.au and returns one page of listings, with prices in Australian dollars. It takes the filters and sorts of eBay's results page: condition, buying format (auction, Buy It Now, accepts offers), price range, free postage, returns, authorised sellers, item location, category and deals, and sort by price plus postage, ending soonest, newly listed or nearest. Each listing gives its item id and link (get-product takes them), title, price (or the low and high end of a price range), unit price, struck-through price, coupon price, delivery line with its price (0 when free), availability (the stock line, else the delivery line), condition as the card writes it, the product's stars and rating count when the card shows them, the seller's name and feedback, auction bids and time left, the country of an item abroad, badges, picture, and whether eBay marks it as an ad. Delivery is priced to Sydney (postcode 2000), as eBay's postage picker sets it. Listings that eBay adds after the matches end are in related, not in items. A query with no match, or a page after the last page, returns an empty items list. When eBay refuses the browser, the run fails with cause blocked.

### How do I automatically search eBay Australia products on ebay.com.au?

Ask an AI agent connected to Reduck to run reduck/ebay.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/search-products

### Is there a ebay.com.au API to search eBay Australia products?

You do not need one. "Search eBay Australia products" drives the real ebay.com.au pages in a browser, so it works whether or not ebay.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, deals, perPage, category, maxPrice, minPrice, condition, freeReturns, buyingFormat, freeShipping, itemLocation, returnsAccepted, authorizedSeller.

### What does it return?

It returns url, page, items, query, total, related, currency, total_text, empty_reason, has_next_page.

### Do I need to be logged in to ebay.com.au?

No. It only uses pages of ebay.com.au that are reachable without signing in.

### Does it change anything on ebay.com.au, or only read data?

It only reads. It looks things up on ebay.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.com.au/search-products
