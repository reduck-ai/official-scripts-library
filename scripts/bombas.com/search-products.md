# Search Bombas products

Automatically search Bombas products on bombas.com. Search the Bombas US store by keyword and get one page of products with their price and stock.

- Site: bombas.com
- Address: `reduck/bombas.com/search-products`
- Updated: 2026-12-31 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find products and compare their prices in US dollars. Each result has its name, link, price, sale price, type and image, and you also get the total number of results. The store matches loosely, so a word it does not know can still return products. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "ankle socks".
- `page` (integer, optional): Result page, 1-based.
- `country` (string, optional): Country to ship to, as a 2-letter code (CA, NL). Default US. The store shows no price in its search for another country than the US: price is then null, and Get Bombas product gives the local price.
- `filters` (array, optional): Filters of the search page as id:value, both taken from filters of an earlier call, e.g. marketed_gender:FEMALE, sock_height:ANKLE, prepack_size:2. Values of one id are combined.
- `page_size` (integer, optional): Products asked per page. The store leaves out of its page a few of the products its search finds, so a page can hold fewer.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): Number of products the store counts for the search.
- `filters` (array, optional): The filters the search offers. Pass id:value in filters.
- `redirected_to` (string | null, optional): The page the store opens in place of search results for some words ("kids", "gift card"): items then holds what that page sells. Null for a normal search.

## FAQ

### What does "Search Bombas products" do?

Search the Bombas store (bombas.com) for products by keyword and return one page of results as the store shows them: name, link, price after pack savings and struck price, the offers that lower it (quantity discount, first-order code), colors, stock, picture, shipping line, and the total. Filters (gender, age, height, material, pack size) come from filters of an earlier call. An optional country sets where the store ships; for another country than the US, the store shows no price in its search. The store matches loosely, so an unknown word can still return products. Some words ("kids", "gift card") open a page of the store in place of results: its products are returned, with redirected_to.

### How do I automatically search Bombas products on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products

### Is there a bombas.com API to search Bombas products?

You do not need one. "Search Bombas products" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, filters, page_size.

### What does it return?

It returns page, items, query, total, filters, redirected_to.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/search-products
