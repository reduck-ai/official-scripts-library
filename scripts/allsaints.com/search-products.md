# Search AllSaints products

Automatically search AllSaints products on allsaints.com. Search AllSaints (allsaints.com), the British fashion brand, by free-text query, with the shop's sort and its filters: gender, colour, size and price range. Returns one page of results in items: each product's id, name, URL, colour, price, the first struck-through price (list_price) and all of them (previous_prices), badges such as "30% Off", promotions such as "EXTRA 20% OFF SALE", pictures and the number of colours. price already holds a promotion that applies to a reduced product. Also returns the total, has_next_page and the colours and sizes that the filters offer for this search. Prices are in pounds for the United Kingdom by default; country sets another country of the shop's country picker, with its own store, range and currency, and ships_to is the place the page then names. The shop sends some words to a category (dresses) or to a product (a product id): the products of that page are returned, and url is its address. A product card shows no stock, delivery or rating, so these fields are null: Get AllSaints product gives the stock and the delivery. items is empty when nothing matches.

- Site: allsaints.com
- Address: `reduck/allsaints.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allsaints.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allsaints.com/search-products
```

## Input

- `query` (string, required): Free-text search query, or a product id.
- `page` (integer, optional): Result page, of limit products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best-matches (Most Wanted), new-arrivals (Newest), price-high-to-low, price-low-to-high. Default: the shop's own order for the search.
- `limit` (integer, optional): Products per page. The shop shows 24 at a time.
- `sizes` (array, optional): Sizes to keep, as filters.sizes gives them for the same search, for example M or 10.
- `colors` (array, optional): Colours to keep, as filters.colors gives them for the same search, for example Black.
- `gender` (string, optional): Keep womenswear or menswear only.
- `country` (string, optional): A country code (NL) for delivery to another country, from the shop's country picker. Default: the United Kingdom store.
- `price_max` (number, optional): Maximum price, in the currency of the store.
- `price_min` (number, optional): Minimum price, in the currency of the store.

## Output

- `url` (string, required): The page the results come from.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the page counts for this search. Null on a page past the last one, where the shop gives no count.
- `filters` (object | null, required): The values the shop's filters offer for this search. Null when the page offers no filter, as when nothing matches.
- `ships_to` (string | null, required): The country, language and currency the page names, for example "United Kingdom | EN (£)".
- `has_next_page` (boolean, required)

## FAQ

### What does "Search AllSaints products" do?

Search AllSaints (allsaints.com), the British fashion brand, by free-text query, with the shop's sort and its filters: gender, colour, size and price range. Returns one page of results in items: each product's id, name, URL, colour, price, the first struck-through price (list_price) and all of them (previous_prices), badges such as "30% Off", promotions such as "EXTRA 20% OFF SALE", pictures and the number of colours. price already holds a promotion that applies to a reduced product. Also returns the total, has_next_page and the colours and sizes that the filters offer for this search. Prices are in pounds for the United Kingdom by default; country sets another country of the shop's country picker, with its own store, range and currency, and ships_to is the place the page then names. The shop sends some words to a category (dresses) or to a product (a product id): the products of that page are returned, and url is its address. A product card shows no stock, delivery or rating, so these fields are null: Get AllSaints product gives the stock and the delivery. items is empty when nothing matches.

### How do I automatically search AllSaints products on allsaints.com?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/search-products

### Is there a allsaints.com API to search AllSaints products?

You do not need one. "Search AllSaints products" drives the real allsaints.com pages in a browser, so it works whether or not allsaints.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, sizes, colors, gender, country, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, filters, ships_to, has_next_page.

### Do I need to be logged in to allsaints.com?

No. It only uses pages of allsaints.com that are reachable without signing in.

### Does it change anything on allsaints.com, or only read data?

It only reads. It looks things up on allsaints.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allsaints.com/search-products
