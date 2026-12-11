# Search Sony Electronics US products

Automatically search Sony Electronics US products on electronics.sony.com. Search the products of Sony Electronics' US store (electronics.sony.com) by text, 12 per page as the store's results show them, with the store's filters and sort. Each item has its name, URL, model code, price in USD with its text, the original price, saving and percent off when it is on offer, badges (for example "New"), the colour or size shown, stock status, delivery message and pictures. filters lists every filter the store offers for this search (category, price range, colour, series, features, offers…) with each value and its count; pass values back in filters to narrow the search. Sort by relevance, price or name. Pass next_page back as page for the next 12; it is null on the last page. A search with no match returns an empty items list, with the store's spelling suggestion when it gives one. Some words (for example "headphones") open a category page instead of a search: the items are then that category's products, redirected_to names the page, and filters or a sort other than relevance are refused for them. A filter the store does not offer for the search is refused, and the valid ones are in filters.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/search-products
```

## Input

- `query` (string, required): The words to search for, for example "noise cancelling" or a model such as "WH-1000XM5".
- `page` (integer, optional): 0 for the first 12 results; next_page of the previous call for the next 12.
- `sort` (string, optional): Order of the results, as the store offers it: relevance, price-asc (lowest first), price-desc (highest first), name-asc, name-desc.
- `filters` (array, optional): Filters as group:value, taken from filters[].options[].value of an earlier call with the same text, for example "category:10187", "price:$50-$199.99" or "color:#212028 | Black". Values of different groups all apply.

## Output

- `url` (string, required): The store page of this search.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `next_page` (integer | null, required): Pass as page for the next 12 results; null on the last page.
- `total_results` (integer, required): How many results the store counts (it can count a few variants apart from the cards it shows).
- `sort` (string, optional)
- `redirected_to` (string | null, optional): The category page the store opened instead of a search, or null.
- `spelling_suggestion` (string | null, optional)

## FAQ

### What does "Search Sony Electronics US products" do?

Search the products of Sony Electronics' US store (electronics.sony.com) by text, 12 per page as the store's results show them, with the store's filters and sort. Each item has its name, URL, model code, price in USD with its text, the original price, saving and percent off when it is on offer, badges (for example "New"), the colour or size shown, stock status, delivery message and pictures. filters lists every filter the store offers for this search (category, price range, colour, series, features, offers…) with each value and its count; pass values back in filters to narrow the search. Sort by relevance, price or name. Pass next_page back as page for the next 12; it is null on the last page. A search with no match returns an empty items list, with the store's spelling suggestion when it gives one. Some words (for example "headphones") open a category page instead of a search: the items are then that category's products, redirected_to names the page, and filters or a sort other than relevance are refused for them. A filter the store does not offer for the search is refused, and the valid ones are in filters.

### How do I automatically search Sony Electronics US products on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/search-products

### Is there a electronics.sony.com API to search Sony Electronics US products?

You do not need one. "Search Sony Electronics US products" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, filters, currency, next_page, redirected_to, total_results, spelling_suggestion.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It only reads. It looks things up on electronics.sony.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/search-products
