# Search Conrad products

Automatically search Conrad products on conrad.de. Search products on Conrad Germany and get one page of results with prices in euros, brand, part number and availability.

- Site: conrad.de
- Address: `reduck/conrad.de/search-products`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to find electronic parts and compare offers. Each product has its Conrad id, name, link, brand, manufacturer part number, barcode, price, seller of the offer and availability. A page has up to 90 results. Without an account, the site shows the business store, so prices are without VAT. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conrad.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conrad.de/search-products
```

## Input

- `query` (string, required): Search words, a product id or a manufacturer part number, as typed in the Conrad search box.
- `page` (integer, optional): The result page, from 1. Conrad shows up to 90 results on a page.

## Output

- `from` (integer | null, required): The position of the first result of this page, from 0.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of results Conrad gives for the search.
- `pageSize` (integer | null, required): The number of results Conrad asked for on this page.
- `redirectUrl` (string | null, required): When Conrad sends this search to a category or brand page instead of results, the link of that page. Then items holds the products that page lists.
- `totalIsExact` (boolean | null, required): False when Conrad gives the total as a lower bound.
- `correctedQuery` (string | null, required): The words Conrad searched instead, when it corrected the query.

## FAQ

### What does "Search Conrad products" do?

Search products on Conrad Germany (conrad.de, the German store) by keywords, and get one page of results in the order the site gives for relevance: each product with its Conrad product id, name, link, brand, manufacturer part number, barcode number, picture, price, price before the discount, prices by quantity, shipping price, seller, how many other offers there are, stock line, delivery line, condition when it is refurbished, and placement (result, sponsored or highlighted). Prices are those of private customers, in euros with VAT, and delivery is for Germany. The site shows no rating, coupon or delivery place, so these are null. A page has up to 90 results: pass page for the next ones. A page after the last result gives an empty list. For words that match nothing, Conrad can give loosely related products. Some words (a brand or a category) send the site to a category page: then the items are the products that page lists, and redirectUrl gives its link.

### How do I automatically search Conrad products on conrad.de?

Ask an AI agent connected to Reduck to run reduck/conrad.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/search-products

### Is there a conrad.de API to search Conrad products?

You do not need one. "Search Conrad products" drives the real conrad.de pages in a browser, so it works whether or not conrad.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns from, page, items, query, total, pageSize, redirectUrl, totalIsExact, correctedQuery.

### Do I need to be logged in to conrad.de?

No. It only uses pages of conrad.de that are reachable without signing in.

### Does it change anything on conrad.de, or only read data?

It only reads. It looks things up on conrad.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conrad.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conrad.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conrad.de/search-products
