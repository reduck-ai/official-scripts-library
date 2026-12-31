# Search Alternate Netherlands products

Automatically search Alternate Netherlands products on alternate.nl. Search products on Alternate Netherlands (alternate.nl) by keywords, and get one page of results in the order the site gives for relevance: each product with its Alternate product id, name, brand, variant line, link, picture, price and currency (euros, VAT included), price before a discount when the card shows one, coupon (the cashback the shopper can claim, such as € 50,00 Cashback, never taken off the price), badges (such as free shipping, or a gift card for a later order), rating and review count, stock line as the site writes it in Dutch, and key specifications. Delivery is for the Netherlands: the site has no choice of place. A page has up to 24 results: pass page for the next ones, and use total to know how many there are. A page after the last one gives an empty list. When the site sends a search to another page (a brand or category page), redirectUrl gives that page and items its products.

- Site: alternate.nl
- Address: `reduck/alternate.nl/search-products`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alternate.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alternate.nl/search-products
```

## Input

- `query` (string, required): Search words, as typed in the Alternate search box.
- `page` (integer, optional): The result page, from 1. Alternate shows up to 24 results on a page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of results Alternate gives for the search.
- `currency` (string, required)
- `lastResult` (integer | null, required)
- `firstResult` (integer | null, required)
- `redirectUrl` (string | null, required): The page the site opened instead of a result list, when it sent the search elsewhere.

## FAQ

### What does "Search Alternate Netherlands products" do?

Search products on Alternate Netherlands (alternate.nl) by keywords, and get one page of results in the order the site gives for relevance: each product with its Alternate product id, name, brand, variant line, link, picture, price and currency (euros, VAT included), price before a discount when the card shows one, coupon (the cashback the shopper can claim, such as € 50,00 Cashback, never taken off the price), badges (such as free shipping, or a gift card for a later order), rating and review count, stock line as the site writes it in Dutch, and key specifications. Delivery is for the Netherlands: the site has no choice of place. A page has up to 24 results: pass page for the next ones, and use total to know how many there are. A page after the last one gives an empty list. When the site sends a search to another page (a brand or category page), redirectUrl gives that page and items its products.

### How do I automatically search Alternate Netherlands products on alternate.nl?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/search-products

### Is there a alternate.nl API to search Alternate Netherlands products?

You do not need one. "Search Alternate Netherlands products" drives the real alternate.nl pages in a browser, so it works whether or not alternate.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total, currency, lastResult, firstResult, redirectUrl.

### Do I need to be logged in to alternate.nl?

No. It only uses pages of alternate.nl that are reachable without signing in.

### Does it change anything on alternate.nl, or only read data?

It only reads. It looks things up on alternate.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.nl/search-products
