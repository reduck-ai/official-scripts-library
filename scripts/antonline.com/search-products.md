# Search antonline.com products

Automatically search antonline.com products on antonline.com. Search the products of antonline.com by keyword, with the site's sort (relevance, price low to high, price high to low), its page size (20, 40, 60 or 80) and its filters. Returns one page of results in items: id, URL, title, image, price, MSRP and the "Save" amount when the site shows them, badges and key features; the price is null when the site shows it only once the item is in the cart. Also returns the total, has_next_page, and the filters the site offers for this search (brand, category, product type, processor and other attributes), each option with its product count and a filter_path to pass back to apply it; options combine by passing the filter_path of the narrowed search. Some keywords lead to a brand or category page instead of a result list: then url says where, and sort and paging do not apply (sort is null). A search with no match returns no items.

- Site: antonline.com
- Address: `reduck/antonline.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/search-products
```

## Input

- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): relevance_desc (Relevance, the site's default), price_asc (Price Low to High) or price_desc (Price High to Low).
- `limit` (integer, optional): Products per page, as the site offers: 20, 40, 60 or 80.
- `query` (string, optional): Free-text search, such as samsung ssd. Required unless filter_path is given.
- `filter_path` (string, optional): The filter_path of a filter option from an earlier call: the search narrowed by that option (and by the filters already applied to that search). Replaces query.

## Output

- `url` (string, required): The page that shows the results; a brand or category page when the site sends the keywords there.
- `items` (array, required): The products of the page, in its order.
- `filters` (array, required): The filter groups the site offers for this search, in its order.
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string | null, optional): The sort applied, or null when the page has no sort (a brand or category landing page).
- `limit` (integer | null, optional): Products per page applied, or null when the page has no page size.
- `query` (string | null, optional)
- `total_results` (integer | null, optional): Products matching, as the site counts them; null on a landing page that shows no count.

## FAQ

### What does "Search antonline.com products" do?

Search the products of antonline.com by keyword, with the site's sort (relevance, price low to high, price high to low), its page size (20, 40, 60 or 80) and its filters. Returns one page of results in items: id, URL, title, image, price, MSRP and the "Save" amount when the site shows them, badges and key features; the price is null when the site shows it only once the item is in the cart. Also returns the total, has_next_page, and the filters the site offers for this search (brand, category, product type, processor and other attributes), each option with its product count and a filter_path to pass back to apply it; options combine by passing the filter_path of the narrowed search. Some keywords lead to a brand or category page instead of a result list: then url says where, and sort and paging do not apply (sort is null). A search with no match returns no items.

### How do I automatically search antonline.com products on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/search-products

### Is there a antonline.com API to search antonline.com products?

You do not need one. "Search antonline.com products" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, limit, query, filter_path.

### What does it return?

It returns url, page, sort, items, limit, query, filters, has_next_page, total_results.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It only reads. It looks things up on antonline.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/search-products
