# Search Babolat products

Automatically search Babolat products on babolat.com. Search babolat.com, the shop of the racquet-sports brand Babolat (tennis, padel, pickleball and badminton racquets, strings, shoes, bags, clothing), by free text or item number. Returns one page of up to 24 products in items, each with its id and URL (for get-product), name, sport, price and the price struck through before a discount, discount badge, currency, pictures, colors, label such as New, rating and review count, with the total number of results. Optional sort, category and filters: categories and refinements list what the shop offers for the search, in the form these inputs take. Prices are those of the US store in US dollars; country reads the store of another country, with its own range and currency, and ships_to is the country the page shows. The cards show no stock, delivery, coupon or condition: those fields are null, and get-product gives them. An empty list means the shop says it has no result, also after the last page.

- Site: babolat.com
- Address: `reduck/babolat.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babolat.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babolat.com/search-products
```

## Input

- `query` (string, required): Free text or item number to search for.
- `page` (integer, optional): Page of results, 24 products a page.
- `sort` (string, optional): Sort order of the shop. Default: most-popular. novelty-most-popular is its New order.
- `limit` (integer, optional): Keep only the first products of the page.
- `country` (string, optional): Code of the country to shop from and deliver to, among the stores of the shop's country picker: US (default), GB, FR, DE, ES, IT, NL, AT, PT, BE. Names are in the language of that store.
- `category` (string, optional): Keep one category, by its id from categories of a search, for example B2C_NAVIGATION_TENNIS_SHOES.
- `refinements` (array, optional): Filters of the search page, each as the value given in refinements of a search, for example COLOR_DESCRIPTION_ERP:Black. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `categories` (array, optional): The categories that hold results, as the page's left column lists them. Pass an id as category.
- `refinements` (array, optional): The other filters of the page. Pass a value in refinements.
- `total_results` (integer | null, optional): The number of results that the page states.

## FAQ

### What does "Search Babolat products" do?

Search babolat.com, the shop of the racquet-sports brand Babolat (tennis, padel, pickleball and badminton racquets, strings, shoes, bags, clothing), by free text or item number. Returns one page of up to 24 products in items, each with its id and URL (for get-product), name, sport, price and the price struck through before a discount, discount badge, currency, pictures, colors, label such as New, rating and review count, with the total number of results. Optional sort, category and filters: categories and refinements list what the shop offers for the search, in the form these inputs take. Prices are those of the US store in US dollars; country reads the store of another country, with its own range and currency, and ships_to is the country the page shows. The cards show no stock, delivery, coupon or condition: those fields are null, and get-product gives them. An empty list means the shop says it has no result, also after the last page.

### How do I automatically search Babolat products on babolat.com?

Ask an AI agent connected to Reduck to run reduck/babolat.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/search-products

### Is there a babolat.com API to search Babolat products?

You do not need one. "Search Babolat products" drives the real babolat.com pages in a browser, so it works whether or not babolat.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, category, refinements.

### What does it return?

It returns url, page, items, query, categories, refinements, has_next_page, total_results.

### Do I need to be logged in to babolat.com?

No. It only uses pages of babolat.com that are reachable without signing in.

### Does it change anything on babolat.com, or only read data?

It only reads. It looks things up on babolat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babolat.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babolat.com/search-products
