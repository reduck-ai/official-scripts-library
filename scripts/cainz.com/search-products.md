# Search Cainz products

Automatically search Cainz products on cainz.com. Search the online shop of Cainz (cainz.com), a Japanese home improvement and household store, by keywords, with its filters (category, price range, size, colour, Cainz original products) and its sort orders. Returns one page of 40 or 80 results: each product's id and URL (Get Cainz product takes both), name, price in yen, picture, rating, review count, sale label, badges and brand, with the total count, the categories found and whether another page follows. Results show no stock, delivery or place, so availability, delivery and ships_to are null even with a zipCode: Get Cainz product gives them. Cainz can show fewer products than the page size, and stops near 2,000 results: a page after its last one fails with a message that says to narrow the search. A search with no match returns an empty list. Texts are in Japanese, so search in Japanese for the best results.

- Site: cainz.com
- Address: `reduck/cainz.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cainz.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cainz.com/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. 洗剤.
- `page` (integer, optional): The page of results, from 1.
- `size` (string, optional): A size as the site's filter writes it, e.g. M or シングル.
- `sort` (string, optional): recommend (おすすめ順), lowPrice (価格が安い順), highPrice (価格が高い順) or popularity (人気順).
- `color` (string, optional): A colour as the site's filter writes it, e.g. ホワイト.
- `zipCode` (string, optional): A Japanese postcode to deliver to (5300001 or 530-0001), set as the site's 配送先変更 picker does. Results name no place.
- `category` (string, optional): A category code, from categories of an earlier search, e.g. t12.
- `maxPrice` (integer, optional): Highest price in yen.
- `minPrice` (integer, optional): Lowest price in yen.
- `pageSize` (integer, optional): Results a page, as the site offers: 40 or 80.
- `cainzOriginal` (boolean, optional): Only Cainz's own products (カインズオリジナル).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `categories` (array, optional)

## FAQ

### What does "Search Cainz products" do?

Search the online shop of Cainz (cainz.com), a Japanese home improvement and household store, by keywords, with its filters (category, price range, size, colour, Cainz original products) and its sort orders. Returns one page of 40 or 80 results: each product's id and URL (Get Cainz product takes both), name, price in yen, picture, rating, review count, sale label, badges and brand, with the total count, the categories found and whether another page follows. Results show no stock, delivery or place, so availability, delivery and ships_to are null even with a zipCode: Get Cainz product gives them. Cainz can show fewer products than the page size, and stops near 2,000 results: a page after its last one fails with a message that says to narrow the search. A search with no match returns an empty list. Texts are in Japanese, so search in Japanese for the best results.

### How do I automatically search Cainz products on cainz.com?

Ask an AI agent connected to Reduck to run reduck/cainz.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/search-products

### Is there a cainz.com API to search Cainz products?

You do not need one. "Search Cainz products" drives the real cainz.com pages in a browser, so it works whether or not cainz.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, size, sort, color, zipCode, category, maxPrice, minPrice, pageSize, cainzOriginal.

### What does it return?

It returns url, page, items, query, currency, categories, has_next_page, total_results.

### Do I need to be logged in to cainz.com?

No. It only uses pages of cainz.com that are reachable without signing in.

### Does it change anything on cainz.com, or only read data?

It only reads. It looks things up on cainz.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cainz.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cainz.com/search-products
