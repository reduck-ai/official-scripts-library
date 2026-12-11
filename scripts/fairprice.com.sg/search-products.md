# Search FairPrice products

Automatically search FairPrice products on fairprice.com.sg. Searches the products of FairPrice Singapore (www.fairprice.com.sg) by words, one page of up to 20 at a time, with a sort (relevance, newest, price, brand) and the filters of the site (brand, country of origin, dietary attributes, price range, promotion group). Returns for each product its id, name, brand, link, picture, pack size, price and price before the discount in SGD, its promotions, rating, review count and stock, plus the filters the results offer, each with the value to pass back in filters. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page.

- Site: fairprice.com.sg
- Address: `reduck/fairprice.com.sg/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fairprice.com.sg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/search-products
```

## Input

- `query` (string, required): The words to search, for example milk.
- `sort` (string, optional): The order of the site: RELEVANCE (Relevancy), NEW_FIRST (Newest), PRICE_ASC (Price: Low to high), PRICE_DESC (Price: High to low), A-Z and Z-A (brand name).
- `limit` (integer, optional): How many products of the page to return, at most 20 (the size of a page of the site).
- `cursor` (string, optional): next_cursor of an earlier call with the same query, sort and filters, for the next page.
- `filters` (array, optional): Values of filters, each as filter of a value in filters of an earlier call, for example brand:marigold or Dietary Attributes:Halal or price:[3 TO 5] or tag:curated-lowest-price-in-30-days.

## Output

- `page` (integer, required): The number of the page read, from 1.
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): How many products match, all pages together.
- `filters` (array, required): The filters the results offer.
- `page_count` (integer, required): How many pages the site gives for the search (it gives at most 50).
- `next_cursor` (string | null, required): Pass it as cursor for the next page. Null on the last page.
- `sort` (string, optional): The sort used.

## FAQ

### What does "Search FairPrice products" do?

Searches the products of FairPrice Singapore (www.fairprice.com.sg) by words, one page of up to 20 at a time, with a sort (relevance, newest, price, brand) and the filters of the site (brand, country of origin, dietary attributes, price range, promotion group). Returns for each product its id, name, brand, link, picture, pack size, price and price before the discount in SGD, its promotions, rating, review count and stock, plus the filters the results offer, each with the value to pass back in filters. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page.

### How do I automatically search FairPrice products on fairprice.com.sg?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/search-products

### Is there a fairprice.com.sg API to search FairPrice products?

You do not need one. "Search FairPrice products" drives the real fairprice.com.sg pages in a browser, so it works whether or not fairprice.com.sg offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor, filters.

### What does it return?

It returns page, sort, items, query, total, filters, page_count, next_cursor.

### Do I need to be logged in to fairprice.com.sg?

No. It only uses pages of fairprice.com.sg that are reachable without signing in.

### Does it change anything on fairprice.com.sg, or only read data?

It only reads. It looks things up on fairprice.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fairprice.com.sg/search-products
