# Search Call It Spring products

Automatically search Call It Spring products on callitspring.com. Search the shoes, boots, sandals and handbags of Call It Spring's Canadian online store (callitspring.com) by free text, with the store's sorts, its filters (category, colour, size, heel type, heel height) and a price range. Returns one page of products: id, handle and URL (which Get Call It Spring product takes), name as the card writes it, price in Canadian dollars, price before the discount, card badge (for example "Best Seller"), picture, colour, gender, sizes in stock and description, with the total and the filter values this search offers. Each colour of a style is a product of its own. The store lists only products that can be bought online. Its search is lenient: a misspelt or unknown word can still return loosely related products, and items is empty only when nothing matches. Cards show no stock line, delivery, condition or rating: those fields are null, and Get Call It Spring product gives the stock and delivery lines. The store ships to addresses in Canada only, at one delivery price, so the search takes no place. English by default, or French.

- Site: callitspring.com
- Address: `reduck/callitspring.com/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callitspring.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callitspring.com/search-products
```

## Input

- `query` (string, required): What to search for, for example "knee-high boots".
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): The store's sort orders: featured (its default), price low to high, price high to low, newest, name A to Z, best sellers.
- `limit` (integer, optional): Products per page.
- `language` (string, optional): Language of the store: en or fr. Search in that language.
- `price_max` (number, optional): Highest price, in Canadian dollars.
- `price_min` (number, optional): Lowest price, in Canadian dollars.
- `refinements` (array, optional): The store's filters, each as id:value taken from refinements of an earlier call for the same search, for example "sp.generic_color:Black", "Category:Ankle Boots" or "all_sizes:womens__8". All of them apply together.

## Output

- `url` (string, required): The search page of the store.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required): The currency of every price: CAD.
- `refinements` (array, required): The filters the store offers for this search.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Call It Spring products" do?

Search the shoes, boots, sandals and handbags of Call It Spring's Canadian online store (callitspring.com) by free text, with the store's sorts, its filters (category, colour, size, heel type, heel height) and a price range. Returns one page of products: id, handle and URL (which Get Call It Spring product takes), name as the card writes it, price in Canadian dollars, price before the discount, card badge (for example "Best Seller"), picture, colour, gender, sizes in stock and description, with the total and the filter values this search offers. Each colour of a style is a product of its own. The store lists only products that can be bought online. Its search is lenient: a misspelt or unknown word can still return loosely related products, and items is empty only when nothing matches. Cards show no stock line, delivery, condition or rating: those fields are null, and Get Call It Spring product gives the stock and delivery lines. The store ships to addresses in Canada only, at one delivery price, so the search takes no place. English by default, or French.

### How do I automatically search Call It Spring products on callitspring.com?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/search-products

### Is there a callitspring.com API to search Call It Spring products?

You do not need one. "Search Call It Spring products" drives the real callitspring.com pages in a browser, so it works whether or not callitspring.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, language, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, total, currency, refinements, has_next_page.

### Do I need to be logged in to callitspring.com?

No. It only uses pages of callitspring.com that are reachable without signing in.

### Does it change anything on callitspring.com, or only read data?

It only reads. It looks things up on callitspring.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callitspring.com/search-products
