# Search ADT products

Automatically search ADT products on adt.com. Search ADT's online shop (ADT Blu security kits, cameras, sensors and accessories) by free text, with the shop's own category and sort order. Returns the products in the shop's order, each with its price and the price before a discount when one is struck through, pictures, rating, number of reviews, badges, tags and colors, plus the shipping line the shop shows and its current announcements. ADT shows all matches on one page: total_results counts them, and limit keeps the first ones. A search with no match returns an empty list. Prices are in US dollars, for the equipment only: ADT asks for a monthly monitoring plan beside it, which Get ADT product gives.

- Site: adt.com
- Address: `reduck/adt.com/search-products`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adt.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adt.com/search-products
```

## Input

- `query` (string, required): The words to search for, for example camera.
- `sort` (string, optional): The shop's sort order: recommended, price low to high, or price high to low.
- `limit` (integer, optional): The most products to return, from the first. Omit for all.
- `category` (string, optional): A category of the shop.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total_results` (integer, required): The number of matches the shop counts.
- `announcements` (array, optional): The messages in the bar at the top of the shop, such as a monitoring offer or the shipping terms.

## FAQ

### What does "Search ADT products" do?

Search ADT's online shop (ADT Blu security kits, cameras, sensors and accessories) by free text, with the shop's own category and sort order. Returns the products in the shop's order, each with its price and the price before a discount when one is struck through, pictures, rating, number of reviews, badges, tags and colors, plus the shipping line the shop shows and its current announcements. ADT shows all matches on one page: total_results counts them, and limit keeps the first ones. A search with no match returns an empty list. Prices are in US dollars, for the equipment only: ADT asks for a monthly monitoring plan beside it, which Get ADT product gives.

### How do I automatically search ADT products on adt.com?

Ask an AI agent connected to Reduck to run reduck/adt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/search-products

### Is there a adt.com API to search ADT products?

You do not need one. "Search ADT products" drives the real adt.com pages in a browser, so it works whether or not adt.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, category.

### What does it return?

It returns url, items, query, announcements, total_results.

### Do I need to be logged in to adt.com?

No. It only uses pages of adt.com that are reachable without signing in.

### Does it change anything on adt.com, or only read data?

It only reads. It looks things up on adt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adt.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adt.com/search-products
