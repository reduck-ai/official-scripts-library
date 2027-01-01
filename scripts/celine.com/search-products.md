# Search Celine products

Automatically search Celine products on celine.com. Search Celine (celine.com), the French fashion house, by free text or product reference, with the site's sort orders and filters (price range, line, category, colour, size, material, available online). Returns one page of results, 20 by default and up to 50, with the total and has_next_page. Each has its reference and link (Get Celine product takes both), name, price, currency, pictures, colour, the first colours the card shows, and the badge of the card, such as 新作 (new). availability is the line of a card that says the product is coming soon or sold in stores only, else null. For some words the site opens one of its categories instead of results: its products are returned, and heading names it. filters lists the values to pass back as filters, and sorts the sort orders. country searches the store of another country that Celine's country picker lists, with its prices, currency and language: Japan by default, so search in Japanese or by model name (Triomphe) there. Some products show no price: price is then null. Cards show no delivery line or rating: Get Celine product gives the delivery, also for a postcode. A search with no match, and a page after the last one, return an empty list. The Japanese store shows its sale to signed-in customers only: a search for it fails with cause login_required.

- Site: celine.com
- Address: `reduck/celine.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/celine.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/celine.com/search-products
```

## Input

- `query` (string, required): Free text, or a product reference.
- `page` (integer, optional): Page of results, of limit products each.
- `sort` (string, optional): prix-asc: lowest price first. prix-desc: highest price first. Default: the site's own order.
- `limit` (integer, optional): Products per page.
- `country` (string, optional): A country code (FR) to search the store of that country, with delivery there. Default: JP.
- `filters` (array, optional): Filters as group:value, taken from filters in the output, for example celMaterial:レザー. Values of one group are alternatives; different groups all apply.
- `max_price` (number, optional): Highest price, in the currency of the store.
- `min_price` (number, optional): Lowest price, in the currency of the store.
- `available_online` (boolean, optional): Keep the products that can be bought online.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null on a page after the last one.
- `sorts` (array, optional)
- `notice` (string | null, optional): The message at the top of the store.
- `filters` (array, optional)
- `heading` (string | null, optional): The category that the site opened instead of results.
- `message` (string | null, optional): What the site says when nothing matches.
- `category` (string | null, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search Celine products" do?

Search Celine (celine.com), the French fashion house, by free text or product reference, with the site's sort orders and filters (price range, line, category, colour, size, material, available online). Returns one page of results, 20 by default and up to 50, with the total and has_next_page. Each has its reference and link (Get Celine product takes both), name, price, currency, pictures, colour, the first colours the card shows, and the badge of the card, such as 新作 (new). availability is the line of a card that says the product is coming soon or sold in stores only, else null. For some words the site opens one of its categories instead of results: its products are returned, and heading names it. filters lists the values to pass back as filters, and sorts the sort orders. country searches the store of another country that Celine's country picker lists, with its prices, currency and language: Japan by default, so search in Japanese or by model name (Triomphe) there. Some products show no price: price is then null. Cards show no delivery line or rating: Get Celine product gives the delivery, also for a postcode. A search with no match, and a page after the last one, return an empty list. The Japanese store shows its sale to signed-in customers only: a search for it fails with cause login_required.

### How do I automatically search Celine products on celine.com?

Ask an AI agent connected to Reduck to run reduck/celine.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celine.com/search-products

### Is there a celine.com API to search Celine products?

You do not need one. "Search Celine products" drives the real celine.com pages in a browser, so it works whether or not celine.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, max_price, min_price, available_online.

### What does it return?

It returns url, page, items, query, sorts, notice, filters, heading, message, category, ships_to, has_next_page, total_results.

### Do I need to be logged in to celine.com?

No. It only uses pages of celine.com that are reachable without signing in.

### Does it change anything on celine.com, or only read data?

It only reads. It looks things up on celine.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/celine.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celine.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/celine.com/search-products
