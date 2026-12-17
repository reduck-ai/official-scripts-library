# Search Orange shop products

Automatically search Orange shop products on orange.fr. Search the Orange shop (boutique.orange.fr) by free text, as its own search box does: phones, refurbished phones, accessories and connected objects, sold by Orange or by marketplace sellers. Returns one page of about 50 results with the total count, has_next_page, and for each item its name, brand, url and id, the cash price shown with the price before the discount, the monthly payment when shown, the seller, the promotion banner, the rating out of 5 with its count, the colours and the picture. Get Orange shop product takes the url. Prices are in euros for a shopper without a plan from Orange. A search that matches nothing returns an empty list. When Orange refuses the browser, the run fails with cause "blocked".

- Site: orange.fr
- Address: `reduck/orange.fr/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/orange.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/orange.fr/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "galaxy s25" or "coque iphone".
- `page` (integer, optional): Result page, about 50 results each. has_next_page says when to stop.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Orange shop products" do?

Search the Orange shop (boutique.orange.fr) by free text, as its own search box does: phones, refurbished phones, accessories and connected objects, sold by Orange or by marketplace sellers. Returns one page of about 50 results with the total count, has_next_page, and for each item its name, brand, url and id, the cash price shown with the price before the discount, the monthly payment when shown, the seller, the promotion banner, the rating out of 5 with its count, the colours and the picture. Get Orange shop product takes the url. Prices are in euros for a shopper without a plan from Orange. A search that matches nothing returns an empty list. When Orange refuses the browser, the run fails with cause "blocked".

### How do I automatically search Orange shop products on orange.fr?

Ask an AI agent connected to Reduck to run reduck/orange.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/search-products

### Is there a orange.fr API to search Orange shop products?

You do not need one. "Search Orange shop products" drives the real orange.fr pages in a browser, so it works whether or not orange.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to orange.fr?

No. It only uses pages of orange.fr that are reachable without signing in.

### Does it change anything on orange.fr, or only read data?

It only reads. It looks things up on orange.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/orange.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/orange.fr/search-products
