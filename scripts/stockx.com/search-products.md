# Search StockX products

Automatically search StockX products on stockx.com. Searches the products of StockX (a resale marketplace of sneakers, apparel, accessories and collectibles) by free text, with the filters of its search page (category, brand, gender, color, condition, activity, below retail, available now, Xpress Ship, by the values `facets` returns) and its sort (featured, or price low to high). Returns one page of up to 40 results (`page`, cut to `limit`), ads included and marked `sponsored`, each with id, name, link, pictures, price and price with fees as the tile shows them in the currency of the browser's region, condition, brand, express ask, retail price as StockX lists it, last sale and sales; the total number of results and pages; and the filters with their values and counts. The price of a product is its lowest ask over all its sizes, and the tile does not say which size: a size can cost much more, so read it with get-product. An ad shows one size (`size`) and its ask. Kids' versions are products of their own, with (GS), (PS), (TD), (Youth) or (Kids) in the name. With the Used or New - Other condition, each result is a group of listings by several sellers, with its cheapest listing and no product link. StockX shows no rating or review. Run it from the United States for prices in US dollars.

- Site: stockx.com
- Address: `reduck/stockx.com/search-products`
- Updated: 2026-12-14 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/stockx.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/stockx.com/search-products
```

## Input

- `query` (string, required): The words to search, for example samba or jordan 4.
- `page` (integer, optional): The page of results, 40 a page. pages says how many there are.
- `sort` (string, optional): The order of the results: featured (the site's order), or price_asc (lowest ask first).
- `limit` (integer, optional): How many results of the page to return, at most 40.
- `filters` (array, optional): Filters to apply, each a facet id and a value as `facets` returns them, for example {"facet": "brand", "value": "adidas"} or {"facet": "below-retail", "value": "true"}. Several values of one facet are combined as the site does.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `sort` (string, required): The order the site applied, as it names it, for example Price: Low to High.
- `items` (array, required): The results in page order, ads included.
- `pages` (integer, required): The number of pages the site offers for this search.
- `query` (string, required)
- `total` (integer, required): The number of results the site gives (it shows at most 1000).
- `facets` (array, required)

## FAQ

### What does "Search StockX products" do?

Searches the products of StockX (a resale marketplace of sneakers, apparel, accessories and collectibles) by free text, with the filters of its search page (category, brand, gender, color, condition, activity, below retail, available now, Xpress Ship, by the values `facets` returns) and its sort (featured, or price low to high). Returns one page of up to 40 results (`page`, cut to `limit`), ads included and marked `sponsored`, each with id, name, link, pictures, price and price with fees as the tile shows them in the currency of the browser's region, condition, brand, express ask, retail price as StockX lists it, last sale and sales; the total number of results and pages; and the filters with their values and counts. The price of a product is its lowest ask over all its sizes, and the tile does not say which size: a size can cost much more, so read it with get-product. An ad shows one size (`size`) and its ask. Kids' versions are products of their own, with (GS), (PS), (TD), (Youth) or (Kids) in the name. With the Used or New - Other condition, each result is a group of listings by several sellers, with its cheapest listing and no product link. StockX shows no rating or review. Run it from the United States for prices in US dollars.

### How do I automatically search StockX products on stockx.com?

Ask an AI agent connected to Reduck to run reduck/stockx.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/search-products

### Is there a stockx.com API to search StockX products?

You do not need one. "Search StockX products" drives the real stockx.com pages in a browser, so it works whether or not stockx.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, sort, items, pages, query, total, facets.

### Do I need to be logged in to stockx.com?

No. It only uses pages of stockx.com that are reachable without signing in.

### Does it change anything on stockx.com, or only read data?

It only reads. It looks things up on stockx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/stockx.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/stockx.com/search-products
