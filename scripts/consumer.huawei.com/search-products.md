# Search Huawei Mexico products

Automatically search Huawei Mexico products on consumer.huawei.com. Searches the products of Huawei Mexico (consumer.huawei.com/mx) by free text, as the site's search box does, one page of 10 at a time. Each result has its name, description, selling points, colours, picture, product line, product id and two links: url, the store page to buy it (which Get Huawei Mexico product reads) when the site offers one, else its product page; and product_page. The search page shows no prices, so price and currency are null: Get Huawei Mexico product gives them. total says how many products match; items is empty when nothing matches. Callers run it on a cloud browser that browses from the Americas.

- Site: consumer.huawei.com
- Address: `reduck/consumer.huawei.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumer.huawei.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example watch or nova 16.
- `page` (integer, optional): Result page, 10 products a page. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Huawei Mexico products" do?

Searches the products of Huawei Mexico (consumer.huawei.com/mx) by free text, as the site's search box does, one page of 10 at a time. Each result has its name, description, selling points, colours, picture, product line, product id and two links: url, the store page to buy it (which Get Huawei Mexico product reads) when the site offers one, else its product page; and product_page. The search page shows no prices, so price and currency are null: Get Huawei Mexico product gives them. total says how many products match; items is empty when nothing matches. Callers run it on a cloud browser that browses from the Americas.

### How do I automatically search Huawei Mexico products on consumer.huawei.com?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/search-products

### Is there a consumer.huawei.com API to search Huawei Mexico products?

You do not need one. "Search Huawei Mexico products" drives the real consumer.huawei.com pages in a browser, so it works whether or not consumer.huawei.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to consumer.huawei.com?

No. It only uses pages of consumer.huawei.com that are reachable without signing in.

### Does it change anything on consumer.huawei.com, or only read data?

It only reads. It looks things up on consumer.huawei.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumer.huawei.com/search-products
