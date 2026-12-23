# Search ITOPYA products

Automatically search ITOPYA products on itopya.com. Search the products of itopya.com, the Turkish computer hardware shop, 20 per page: each product's id, link, name, picture, price in Turkish lira (the cart price "Sepette" when the card shows one, with the price before it), the struck-through price, the discount badge and the price label ("Son 7 Günün En Düşük Fiyatı"), the installment line, and the parts of a ready-made system. Optional: the sort the site offers, in-stock products only, and the page. Returns the result count the site shows; an empty list when the site says nothing matches. A product with no price on its card is out of stock: its price is null.

- Site: itopya.com
- Address: `reduck/itopya.com/search-products`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/itopya.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/itopya.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the site's search box.
- `page` (integer, optional): Page of 20 results, from 1.
- `sort` (string, optional): The site's sort: eyu newest (the site's default), edf lowest price, eyf highest price, aaz name A-Z, aza name Z-A, csu best sellers, pgu by rating, ygu by review count.
- `in_stock` (boolean, optional): Keep only the products in stock (the site's Stoktakiler box).

## Output

- `url` (string, required)
- `items` (array, required)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `message` (string | null, optional): What the site shows when nothing matches.
- `currency` (string, optional)
- `has_more` (boolean, optional)
- `total_text` (string | null, optional)

## FAQ

### What does "Search ITOPYA products" do?

Search the products of itopya.com, the Turkish computer hardware shop, 20 per page: each product's id, link, name, picture, price in Turkish lira (the cart price "Sepette" when the card shows one, with the price before it), the struck-through price, the discount badge and the price label ("Son 7 Günün En Düşük Fiyatı"), the installment line, and the parts of a ready-made system. Optional: the sort the site offers, in-stock products only, and the page. Returns the result count the site shows; an empty list when the site says nothing matches. A product with no price on its card is out of stock: its price is null.

### How do I automatically search ITOPYA products on itopya.com?

Ask an AI agent connected to Reduck to run reduck/itopya.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/itopya.com/search-products

### Is there a itopya.com API to search ITOPYA products?

You do not need one. "Search ITOPYA products" drives the real itopya.com pages in a browser, so it works whether or not itopya.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, in_stock.

### What does it return?

It returns url, page, items, total, message, currency, has_more, total_text.

### Do I need to be logged in to itopya.com?

No. It only uses pages of itopya.com that are reachable without signing in.

### Does it change anything on itopya.com, or only read data?

It only reads. It looks things up on itopya.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/itopya.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/itopya.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/itopya.com/search-products
