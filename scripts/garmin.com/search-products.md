# Search Garmin products

Automatically search Garmin products on garmin.com. Search the Garmin US store and get 12 products a page, with their part numbers and prices in US dollars.

- Site: garmin.com
- Address: `reduck/garmin.com/search-products`
- Updated: 2026-12-23 (v6)
- Author: Reduck AI (reduck)

## About

Use it to find a Garmin device or accessory. For each product you get the part number, name, description, type, link, image and price when Garmin sells it online. Pass the part number to the Get Garmin product or Add to Garmin cart script. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "forerunner" or "edge bike computer".
- `page` (integer, optional): Page of results, 12 a page, from 1.
- `country` (string, optional): Country code of the Garmin store to search (e.g. CH, DE, GB): names, prices and currency are that store's. The United States when left out. A country with no store on garmin.com is refused with the list of those that have one.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Garmin products" do?

Search the Garmin store (garmin.com) of a country by keywords, 12 products a page, in the site's own order: for each product its part number (pass it to Get Garmin product with the same country, or, for the US store, to Add to Garmin cart), product id, name, variation, short description, type, link, image, its current price and struck-through price in the store's currency when Garmin sells it online, and the location the store is for, plus the total number of results and whether another page follows. The US store unless a country is given; 34 countries have a store on garmin.com, and any other is refused with their list. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Garmin products on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/search-products

### Is there a garmin.com API to search Garmin products?

You do not need one. "Search Garmin products" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It only reads. It looks things up on garmin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/search-products
