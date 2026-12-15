# Search Mercari US products

Automatically search Mercari US products on mercari.com. Search the listings of Mercari US (mercari.com) by text, category or brand, with the filters of its search page: condition, on sale or sold, price range in US dollars, and its sort orders. Returns up to limit items from the first results Mercari loads (100 for a search, 50 when only one brand or one category is given, which opens that brand or category page), each with id, name, URL, photos, price, the earlier price when the seller lowered it, the deal label as Mercari writes it, brand and category with their ids, condition, status and availability (the SOLD badge of a sold item), plus the count of results Mercari gives and whether there are more. A search card shows no rating, shipping or delivery: those fields are null here, and get-product gives them. A search with no match returns an empty list. A browser Mercari refuses ends with a blocked error.

- Site: mercari.com
- Address: `reduck/mercari.com/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/search-products
```

## Input

- `sort` (string, optional): best_match (the default), newest, price_low (lowest price first), price_high (highest price first), recently_sold.
- `limit` (integer, optional): How many items to return, from the first. Mercari loads 100 results at a time: this script reads only those.
- `query` (string, optional): Free-text search, as typed in Mercari's search box. Optional when category_ids or brand_ids is given.
- `status` (string, optional): on_sale (items you can buy, the default), sold (sold items), or all.
- `brand_ids` (array, optional): Mercari brand ids (brand_id of an item, for example 319 for Apple). Several ids are alternatives.
- `price_max` (number, optional): In US dollars.
- `price_min` (number, optional): In US dollars.
- `conditions` (array, optional): Keep the items in these conditions. All conditions when omitted.
- `category_ids` (array, optional): Mercari category ids (category_id of an item, for example 7 for Electronics or 778 for Cell phones & smartphones). Several ids are alternatives.

## Output

- `url` (string, required): The Mercari search page read, with its filters.
- `items` (array, required): The results in the order of the page. Empty when nothing matches.
- `query` (string | null, optional)
- `has_more` (boolean, optional): True when Mercari has more results than the items returned.
- `total_count` (integer | null, optional): How many results Mercari counts for the search.

## FAQ

### What does "Search Mercari US products" do?

Search the listings of Mercari US (mercari.com) by text, category or brand, with the filters of its search page: condition, on sale or sold, price range in US dollars, and its sort orders. Returns up to limit items from the first results Mercari loads (100 for a search, 50 when only one brand or one category is given, which opens that brand or category page), each with id, name, URL, photos, price, the earlier price when the seller lowered it, the deal label as Mercari writes it, brand and category with their ids, condition, status and availability (the SOLD badge of a sold item), plus the count of results Mercari gives and whether there are more. A search card shows no rating, shipping or delivery: those fields are null here, and get-product gives them. A search with no match returns an empty list. A browser Mercari refuses ends with a blocked error.

### How do I automatically search Mercari US products on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/search-products

### Is there a mercari.com API to search Mercari US products?

You do not need one. "Search Mercari US products" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Optional: sort, limit, query, status, brand_ids, price_max, price_min, conditions, category_ids.

### What does it return?

It returns url, items, query, has_more, total_count.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It only reads. It looks things up on mercari.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/search-products
