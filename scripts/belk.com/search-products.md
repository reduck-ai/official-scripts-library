# Search Belk products

Automatically search Belk products on belk.com. Search Belk (belk.com, US) products by keywords, 60 a page, in items: id, name, brand, link, picture, price now and price before the discount in USD, the price after a coupon with its code, rating and review count, badge, the offers each card shows, colors and whether a partner seller sells it, plus the result count as Belk shows it (for example "10,000+"). Belk's search cards show no stock, delivery line or delivery place, so those fields are null: Get Belk product gives them for a ZIP code. Belk answers keywords it does not know with close matches, not with an empty list. A page past the last one gives an empty list.

- Site: belk.com
- Address: `reduck/belk.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belk.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belk.com/search-products
```

## Input

- `query` (string, required): Keywords, for example "dress".
- `page` (integer, optional): Results page, 60 products a page.
- `zipCode` (string, optional): US ZIP code to deliver to, 5 digits, for example 10001. Belk's search cards are the same for every ZIP code: Get Belk product gives the delivery to one.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): USD: Belk prices in US dollars.
- `url` (string, optional)
- `total` (integer | null, optional): Number of matching products, or null when Belk gives only a lower bound (see total_text).
- `total_text` (string | null, optional): The count as Belk shows it, for example "10,000+".

## FAQ

### What does "Search Belk products" do?

Search Belk (belk.com, US) products by keywords, 60 a page, in items: id, name, brand, link, picture, price now and price before the discount in USD, the price after a coupon with its code, rating and review count, badge, the offers each card shows, colors and whether a partner seller sells it, plus the result count as Belk shows it (for example "10,000+"). Belk's search cards show no stock, delivery line or delivery place, so those fields are null: Get Belk product gives them for a ZIP code. Belk answers keywords it does not know with close matches, not with an empty list. A page past the last one gives an empty list.

### How do I automatically search Belk products on belk.com?

Ask an AI agent connected to Reduck to run reduck/belk.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/search-products

### Is there a belk.com API to search Belk products?

You do not need one. "Search Belk products" drives the real belk.com pages in a browser, so it works whether or not belk.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, total, currency, total_text.

### Do I need to be logged in to belk.com?

No. It only uses pages of belk.com that are reachable without signing in.

### Does it change anything on belk.com, or only read data?

It only reads. It looks things up on belk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belk.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belk.com/search-products
