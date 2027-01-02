# Search Aosom France products

Automatically search Aosom France products on aosom.fr. Search Aosom France (aosom.fr: furniture, garden, sport, toys, pets) by words or by a product reference, 30 products a page, in the shop's order, with its sorts, filters and price range. For some words, such as fauteuil or parasol, the shop opens one of its categories, or a brand page, instead of a search: items are then the products of that page, and url says which. Each product has its id and link (Get Aosom France product takes either), name, price in euros, the struck-through price and discount, badges, the promotion to claim with its condition (coupon, never taken off price), pictures, delivery line, rating and its other colours or models. availability is the shop's words for a product that is out of stock, else its delivery line. filters gives the filters of this search with the value to pass back; they differ from one page to another, and a filter or a sort that the page does not offer is refused. has_next_page says when to stop. A search with no match returns an empty list. Cards show no number of reviews, condition or delivery place: those are null. Texts are in French.

- Site: aosom.fr
- Address: `reduck/aosom.fr/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aosom.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aosom.fr/search-products
```

## Input

- `query` (string, required): Words to search, in French, or a product reference such as 83B-927V00BG.
- `page` (integer, optional): Page of results, 30 products each.
- `sort` (string, optional): The shop's sort orders. best_discount exists on searches only, not on the category and brand pages that some words open.
- `limit` (integer, optional): How many products of the page to return, from its first.
- `filters` (array, optional): Filters to apply, each the value of an option of filters in an earlier answer for the same query. Options of one group are alternatives; groups add up.
- `price_max` (number, optional): Highest price, in euros.
- `price_min` (number, optional): Lowest price, in euros.

## Output

- `url` (string, required): The page the shop opened for the query: a search, a category or a brand.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `title` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null past the last page, where the shop gives no count.

## FAQ

### What does "Search Aosom France products" do?

Search Aosom France (aosom.fr: furniture, garden, sport, toys, pets) by words or by a product reference, 30 products a page, in the shop's order, with its sorts, filters and price range. For some words, such as fauteuil or parasol, the shop opens one of its categories, or a brand page, instead of a search: items are then the products of that page, and url says which. Each product has its id and link (Get Aosom France product takes either), name, price in euros, the struck-through price and discount, badges, the promotion to claim with its condition (coupon, never taken off price), pictures, delivery line, rating and its other colours or models. availability is the shop's words for a product that is out of stock, else its delivery line. filters gives the filters of this search with the value to pass back; they differ from one page to another, and a filter or a sort that the page does not offer is refused. has_next_page says when to stop. A search with no match returns an empty list. Cards show no number of reviews, condition or delivery place: those are null. Texts are in French.

### How do I automatically search Aosom France products on aosom.fr?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/search-products

### Is there a aosom.fr API to search Aosom France products?

You do not need one. "Search Aosom France products" drives the real aosom.fr pages in a browser, so it works whether or not aosom.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, sorts, title, filters, currency, has_next_page, total_results.

### Do I need to be logged in to aosom.fr?

No. It only uses pages of aosom.fr that are reachable without signing in.

### Does it change anything on aosom.fr, or only read data?

It only reads. It looks things up on aosom.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aosom.fr/search-products
