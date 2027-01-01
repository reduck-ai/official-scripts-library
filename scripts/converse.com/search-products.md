# Search Converse products

Automatically search Converse products on converse.com. Search the US store of Converse (converse.com) by free text, with the store's own sort orders and filters (gender, shoe type, size, width, color, material, style, collection). Returns one page of results in items, with the total count and the filters the store offers for this search. Each item has its id, name, link, price in US dollars, price before a discount, promotion line, coupon (an offer the shopper must act on to pay less, when the card shows one), pictures, badges and number of colors. When a card shows a range over its colors ("$59.97 - $95.00"), price is the first amount and price_max the second: Get Converse product gives the price of one color. Result cards show no rating, stock or delivery, so these fields are null there; the store's sign-up offer is on the product page only. The store answers some words with one of its categories ("platform"), whose products are then returned, and a style number with the page of that one product. A search with no match returns an empty list. The store has no delivery place to choose.

- Site: converse.com
- Address: `reduck/converse.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/converse.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/converse.com/search-products
```

## Input

- `query` (string, required): Free-text search, or a style number such as 162050C.
- `page` (integer, optional): Page of results, of limit products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Featured (the default), Newest-to-Oldest, price-low-to-high, price-high-to-low, turnto-ratings (ratings high to low).
- `limit` (integer, optional): Products per page.
- `filters` (array, optional): Filters as id:value, with the id of a group and the value of one of its options, from filters of an earlier call for the same query: gender:Women, colorFamily:Black, adultsMcidSize:M8W10. Values of one group are alternatives; different groups all apply. One price range at a time. A filter the store does not offer for the query is refused.

## Output

- `url` (string, required): The page of the store that answered: its search, a category, or one product.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the store offers for these results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the store shows. Null on a page past the last one.

## FAQ

### What does "Search Converse products" do?

Search the US store of Converse (converse.com) by free text, with the store's own sort orders and filters (gender, shoe type, size, width, color, material, style, collection). Returns one page of results in items, with the total count and the filters the store offers for this search. Each item has its id, name, link, price in US dollars, price before a discount, promotion line, coupon (an offer the shopper must act on to pay less, when the card shows one), pictures, badges and number of colors. When a card shows a range over its colors ("$59.97 - $95.00"), price is the first amount and price_max the second: Get Converse product gives the price of one color. Result cards show no rating, stock or delivery, so these fields are null there; the store's sign-up offer is on the product page only. The store answers some words with one of its categories ("platform"), whose products are then returned, and a style number with the page of that one product. A search with no match returns an empty list. The store has no delivery place to choose.

### How do I automatically search Converse products on converse.com?

Ask an AI agent connected to Reduck to run reduck/converse.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/search-products

### Is there a converse.com API to search Converse products?

You do not need one. "Search Converse products" drives the real converse.com pages in a browser, so it works whether or not converse.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, filters, has_next_page, total_results.

### Do I need to be logged in to converse.com?

No. It only uses pages of converse.com that are reachable without signing in.

### Does it change anything on converse.com, or only read data?

It only reads. It looks things up on converse.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/converse.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/converse.com/search-products
