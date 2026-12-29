# Search amiami.jp products

Automatically search amiami.jp products on amiami.jp. Search the AmiAmi online shop (amiami.jp) by keyword, with its sale filter, its sort and its pages of up to 60 products. Each product has its name, price in yen, discount rate, picture and badges. An empty list when the shop finds no match.

- Site: amiami.jp
- Address: `reduck/amiami.jp/search-products`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amiami.jp/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amiami.jp/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): The page of results, each of limit products
- `sort` (string, optional): おすすめ順, 新着順, 価格が安い, 価格が高い, 発売日が新しい
- `limit` (integer, optional): Products per page
- `sale_only` (boolean, optional)

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search amiami.jp products" do?

Search the AmiAmi online shop (amiami.jp) by keyword, with its sale filter, its sort and its pages of up to 60 products. Each product has its name, price in yen, discount rate, picture and badges. An empty list when the shop finds no match.

### How do I automatically search amiami.jp products on amiami.jp?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/search-products

### Is there a amiami.jp API to search amiami.jp products?

You do not need one. "Search amiami.jp products" drives the real amiami.jp pages in a browser, so it works whether or not amiami.jp offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, sale_only.

### What does it return?

It returns page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to amiami.jp?

No. It only uses pages of amiami.jp that are reachable without signing in.

### Does it change anything on amiami.jp, or only read data?

It only reads. It looks things up on amiami.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amiami.jp/search-products
