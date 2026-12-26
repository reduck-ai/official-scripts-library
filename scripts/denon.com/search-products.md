# Search Denon products

Automatically search Denon products on denon.com. Search the products of Denon (denon.com) by free-text query, 18 at a time, with the store's own filters (product type, channels, power, streaming, price range and the others its search page shows) and its sort orders. country picks the store, as Denon's country picker does: US by default; CA, GB, DE, AT, FR, NL and BE also sell online, each with its own products, prices and currency, and other countries list products with no price. Each item has its product id, name, tagline, URL, images, price and currency, the MSRP it is reduced from when the page shows one, its badge ("Sale", "New", "Refurbished", "Archived"), its condition when it is refurbished, and ships_to, the country the page names. Denon's search shows no stock, rating or delivery on a product, so these are null: Get Denon product gives them. Returns the filters and sorts the search offers, with their values, to pass back. Pass next_cursor back as cursor for the next products; it is null on the last page. For some words, Denon opens a category page: its products are returned. A query with no match returns no items.

- Site: denon.com
- Address: `reduck/denon.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "receiver" or "AVR-X3800H".
- `sort` (string, optional): A sort order by its id from sorts: Featured (default), top-sellers, price-low-to-high, price-high-to-low, product-name-ascending, product-name-descending.
- `cursor` (integer, optional): next_cursor of the previous call, for the next 18 products; 0 for the first.
- `country` (string, optional): The country to deliver to, as a two-letter code, as Denon's country picker sets it. Default US. Denon sells online in US, CA, GB, DE, AT, FR, NL and BE, each with its own products, prices and currency. AU, CN, HK and JP have a site that shows no price, and any other country gets Denon's Global site, which shows no price either.
- `refinements` (array, optional): Filters of the search page, each as group:value, with the group id and a value from filters of an earlier call in the same country, for example "product-type:AV Receivers" or "price:$500 - $999.99". Values of one group are alternatives; different groups all apply. Case is ignored.

## Output

- `url` (string, required): The page Denon shows for the search: its search page, or the category it opens for some words.
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next products; null on the last page.
- `sort` (string | null, optional): The sort applied, or null for the default (Featured).
- `refinements` (array, optional): The filters applied, as group:value.
- `total_count` (integer | null, optional): The number of products the search finds, with the filters applied.

## FAQ

### What does "Search Denon products" do?

Search the products of Denon (denon.com) by free-text query, 18 at a time, with the store's own filters (product type, channels, power, streaming, price range and the others its search page shows) and its sort orders. country picks the store, as Denon's country picker does: US by default; CA, GB, DE, AT, FR, NL and BE also sell online, each with its own products, prices and currency, and other countries list products with no price. Each item has its product id, name, tagline, URL, images, price and currency, the MSRP it is reduced from when the page shows one, its badge ("Sale", "New", "Refurbished", "Archived"), its condition when it is refurbished, and ships_to, the country the page names. Denon's search shows no stock, rating or delivery on a product, so these are null: Get Denon product gives them. Returns the filters and sorts the search offers, with their values, to pass back. Pass next_cursor back as cursor for the next products; it is null on the last page. For some words, Denon opens a category page: its products are returned. A query with no match returns no items.

### How do I automatically search Denon products on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products

### Is there a denon.com API to search Denon products?

You do not need one. "Search Denon products" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, country, refinements.

### What does it return?

It returns url, sort, items, query, sorts, filters, next_cursor, refinements, total_count.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/search-products
