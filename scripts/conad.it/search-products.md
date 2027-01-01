# Search Conad products

Automatically search Conad products on conad.it. Search Conad's online shop (spesaonline.conad.it) by free text, one page of 40 products at a time, with the shop's own sort orders and filters (category, brand, offers, dietary needs, region). Each product has its name, URL, id, brand, price, price before a discount, coupon (the lower price for holders of a Conad card), price per unit, quantity, picture, discount label, end of the offer and badges. Conad's prices, offers and range depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), ships_to names that store, and availability gives its first pickup time. The refinements output lists the filters of the search, to pass back as group:value. Conad shows no ratings and no delivery price on its products, so these fields are null.

- Site: conad.it
- Address: `reduck/conad.it/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conad.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conad.it/search-products
```

## Input

- `query` (string, required): Free-text search, for example "nutella".
- `page` (integer, optional): Result page, 40 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop: ril (relevance, the default), nuovo (newest), nome-asc, nome-desc, prezzo-asc (cheapest first), prezzo-desc, prezzokg-asc (cheapest per kg or litre first), prezzokg-desc, sconto-desc (largest discount first).
- `limit` (integer, optional): The most products to return from the page. Default: all of them.
- `zipCode` (string, optional): Italian postcode: prices, offers and range are those of the pickup store nearest to it. Default 20121 (Milano).
- `refinements` (array, optional): Filters as group:value, from the refinements of an earlier call, for example "brand:NUTELLA" or "group-esigenze:bio|true". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the shop counts for this search. 0 when nothing matches.
- `currency` (string, required)
- `ships_to` (string | null, required): The pickup store the page names, as on each item. Null when there is no item.
- `refinements` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Conad products" do?

Search Conad's online shop (spesaonline.conad.it) by free text, one page of 40 products at a time, with the shop's own sort orders and filters (category, brand, offers, dietary needs, region). Each product has its name, URL, id, brand, price, price before a discount, coupon (the lower price for holders of a Conad card), price per unit, quantity, picture, discount label, end of the offer and badges. Conad's prices, offers and range depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), ships_to names that store, and availability gives its first pickup time. The refinements output lists the filters of the search, to pass back as group:value. Conad shows no ratings and no delivery price on its products, so these fields are null.

### How do I automatically search Conad products on conad.it?

Ask an AI agent connected to Reduck to run reduck/conad.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/search-products

### Is there a conad.it API to search Conad products?

You do not need one. "Search Conad products" drives the real conad.it pages in a browser, so it works whether or not conad.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, refinements.

### What does it return?

It returns url, page, items, query, total, currency, ships_to, refinements, has_next_page.

### Do I need to be logged in to conad.it?

No. It only uses pages of conad.it that are reachable without signing in.

### Does it change anything on conad.it, or only read data?

It only reads. It looks things up on conad.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conad.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conad.it/search-products
