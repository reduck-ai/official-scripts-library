# Search JB Hi-Fi products

Automatically search JB Hi-Fi products on jbhifi.com.au. Search JB Hi-Fi Australia (jbhifi.com.au) by free text, with the site's sort orders. Returns the first page of results as the site shows it (36 products) with the total count of results and whether there are more: each product's SKU, link, name, brand, price in AUD, the struck-through ticket price and the saving when the card shows a reduced price, picture, rating and review count, badges (On Sale, Red Hot Deal, promotions), when the reduced price ends, JB Hi-Fi's stock statement and whether a Marketplace seller sells it. A search with no match returns an empty list.

- Site: jbhifi.com.au
- Address: `reduck/jbhifi.com.au/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbhifi.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `sort` (string, optional): Sort order of the site: best_match (default), price_asc, price_desc, published_at_desc (new to old), published_at_asc, title_asc, title_desc, rating_desc (highest rated).

## Output

- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): AUD, the currency of every price.
- `total_results` (integer | null, required): The count of results the page states ("211 results").
- `url` (string, optional)
- `has_more` (boolean, optional): True when the search has more results than this first page holds.

## FAQ

### What does "Search JB Hi-Fi products" do?

Search JB Hi-Fi Australia (jbhifi.com.au) by free text, with the site's sort orders. Returns the first page of results as the site shows it (36 products) with the total count of results and whether there are more: each product's SKU, link, name, brand, price in AUD, the struck-through ticket price and the saving when the card shows a reduced price, picture, rating and review count, badges (On Sale, Red Hot Deal, promotions), when the reduced price ends, JB Hi-Fi's stock statement and whether a Marketplace seller sells it. A search with no match returns an empty list.

### How do I automatically search JB Hi-Fi products on jbhifi.com.au?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/search-products

### Is there a jbhifi.com.au API to search JB Hi-Fi products?

You do not need one. "Search JB Hi-Fi products" drives the real jbhifi.com.au pages in a browser, so it works whether or not jbhifi.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort.

### What does it return?

It returns url, items, query, currency, has_more, total_results.

### Do I need to be logged in to jbhifi.com.au?

No. It only uses pages of jbhifi.com.au that are reachable without signing in.

### Does it change anything on jbhifi.com.au, or only read data?

It only reads. It looks things up on jbhifi.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbhifi.com.au/search-products
