# Search Cash Converters France products

Automatically search Cash Converters France products on cashconverters.fr. Search the second-hand items that Cash Converters France (cashconverters.fr: phones, consoles, video games, computers, image and sound) sells online, by free text, 20 products a page, with the site's filters and a price range. Returns query, page, page_count, total_results, has_next_page, currency (EUR), refinements (the filters the site offers for this search, each option with its count and the value to pass back) and items: id and url (either goes to Get Cash Converters France product), name, price (the cheapest offer), offer_count, stores (the shops that sell it), brand, colour, category, images. The site has no sort. The result cards show no earlier price, stock, condition, delivery or rating, so those fields are null: Get Cash Converters France product gives the condition and the delivery. The site can answer with loosely related products. A search with no match, or a page past the last one, gives an empty list. An unknown filter group fails with an error that lists the groups. The shop asks for a place only at checkout, so no postcode or country can be set. Texts are in French.

- Site: cashconverters.fr
- Address: `reduck/cashconverters.fr/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "iphone 13".
- `page` (integer, optional): Result page, 20 products a page.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call, for example "brand:Samsung" or "store:CAMBRAI". Values of one group are alternatives; different groups all apply.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `price_range` (object | null, optional): The bounds of the site's price filter for this search. Null when nothing matches.

## FAQ

### What does "Search Cash Converters France products" do?

Search the second-hand items that Cash Converters France (cashconverters.fr: phones, consoles, video games, computers, image and sound) sells online, by free text, 20 products a page, with the site's filters and a price range. Returns query, page, page_count, total_results, has_next_page, currency (EUR), refinements (the filters the site offers for this search, each option with its count and the value to pass back) and items: id and url (either goes to Get Cash Converters France product), name, price (the cheapest offer), offer_count, stores (the shops that sell it), brand, colour, category, images. The site has no sort. The result cards show no earlier price, stock, condition, delivery or rating, so those fields are null: Get Cash Converters France product gives the condition and the delivery. The site can answer with loosely related products. A search with no match, or a page past the last one, gives an empty list. An unknown filter group fails with an error that lists the groups. The shop asks for a place only at checkout, so no postcode or country can be set. Texts are in French.

### How do I automatically search Cash Converters France products on cashconverters.fr?

Ask an AI agent connected to Reduck to run reduck/cashconverters.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/search-products

### Is there a cashconverters.fr API to search Cash Converters France products?

You do not need one. "Search Cash Converters France products" drives the real cashconverters.fr pages in a browser, so it works whether or not cashconverters.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, price_max, price_min, refinements.

### What does it return?

It returns page, items, query, currency, page_count, price_range, refinements, has_next_page, total_results.

### Do I need to be logged in to cashconverters.fr?

No. It only uses pages of cashconverters.fr that are reachable without signing in.

### Does it change anything on cashconverters.fr, or only read data?

It only reads. It looks things up on cashconverters.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.fr/search-products
