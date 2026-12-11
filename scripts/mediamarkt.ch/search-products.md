# Search MediaMarkt Switzerland products

Automatically search MediaMarkt Switzerland products on mediamarkt.ch. Search MediaMarkt Switzerland (mediamarkt.ch) by free-text query, with the site's sort orders, a price range and the filters of its filter column (brand, category, rating, color and the product's own attributes). Returns one page of 12 products: product id, name, link, brand, barcode number, price and struck-through price in Swiss francs (CHF), discount, rating, review count, image, the stock line and the delivery line the card shows, delivery dates, whether delivery is free, and seller (MediaMarkt or a Marketplace seller), plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. Pass a product's url or product_id to Get MediaMarkt Switzerland product for its full page and its shipping price. MediaMarkt sends some queries (a category word or a brand) to a category, brand or theme page: then redirect_url gives that page, and the results are the products it lists with the same page, sort and filters, or no items when it is a theme page without a list. A query with no exact match can still return products the site finds close to it. Paging stops at page 30. Texts are in German. Runs on a cloud browser in eu-central-1 without a proxy.

- Site: mediamarkt.ch
- Address: `reduck/mediamarkt.ch/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediamarkt.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/search-products
```

## Input

- `query` (string, required): Free-text search query, in German or any word the shop knows.
- `page` (integer, optional): Result page, 12 products a page. MediaMarkt stops at page 30. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price_asc, price_desc, rating (customer rating), bestseller, newest, availability.
- `filters` (array, optional): Filters from the site's filter column, each as field:value exactly as the filter of a value in facets gives it, for example "brand:SONY" or "customerratingNoDec:[4 TO 5]". Values of one field are alternatives; different fields all apply.
- `price_max` (number, optional): Maximum price in Swiss francs.
- `price_min` (number, optional): Minimum price in Swiss francs.

## Output

- `url` (string, required): The page that gave the results.
- `page` (integer, required)
- `items` (array, required): Products of this page in the site's order.
- `query` (string, required)
- `facets` (array, required): The filter values the site offers for this search, with the filter string to pass back in filters. Price is the price_min and price_max arguments.
- `currency` (string, required): The currency of every price, as a code: CHF.
- `page_count` (integer | null, required)
- `redirect_url` (string | null, required): Set when MediaMarkt opened one of its category, brand or theme pages for this query instead of the search results. Null for a normal search.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of products that match. Null when the query opened a theme page that lists no products.

## FAQ

### What does "Search MediaMarkt Switzerland products" do?

Search MediaMarkt Switzerland (mediamarkt.ch) by free-text query, with the site's sort orders, a price range and the filters of its filter column (brand, category, rating, color and the product's own attributes). Returns one page of 12 products: product id, name, link, brand, barcode number, price and struck-through price in Swiss francs (CHF), discount, rating, review count, image, the stock line and the delivery line the card shows, delivery dates, whether delivery is free, and seller (MediaMarkt or a Marketplace seller), plus the total count, has_next_page and the filter values the site offers, each with the filter string to pass back. Pass a product's url or product_id to Get MediaMarkt Switzerland product for its full page and its shipping price. MediaMarkt sends some queries (a category word or a brand) to a category, brand or theme page: then redirect_url gives that page, and the results are the products it lists with the same page, sort and filters, or no items when it is a theme page without a list. A query with no exact match can still return products the site finds close to it. Paging stops at page 30. Texts are in German. Runs on a cloud browser in eu-central-1 without a proxy.

### How do I automatically search MediaMarkt Switzerland products on mediamarkt.ch?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/search-products

### Is there a mediamarkt.ch API to search MediaMarkt Switzerland products?

You do not need one. "Search MediaMarkt Switzerland products" drives the real mediamarkt.ch pages in a browser, so it works whether or not mediamarkt.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, currency, page_count, redirect_url, has_next_page, total_results.

### Do I need to be logged in to mediamarkt.ch?

No. It only uses pages of mediamarkt.ch that are reachable without signing in.

### Does it change anything on mediamarkt.ch, or only read data?

It only reads. It looks things up on mediamarkt.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediamarkt.ch/search-products
