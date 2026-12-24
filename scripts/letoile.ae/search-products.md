# Search Letoile UAE products

Automatically search Letoile UAE products on letoile.ae. Search the Letoile UAE beauty store (letoile.ae) by free text, with the site's sort (relevance, price low to high, price high to low), its price range in AED, its brand filter and its other filters (colour, gender, volume, notes and more, as the filter's name and value). Returns one page of 16 results: each product's id, URL, name, brand, variant line, price and the struck price before a discount with its discount badge, currency (AED), pictures and stock line ("Sold out"), plus the count the site gives, the last page and whether a next page exists. A sold-out product has no price. When nothing matches, items is empty.

- Site: letoile.ae
- Address: `reduck/letoile.ae/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/letoile.ae/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/letoile.ae/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 16 results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price-ascending (low to high), price-descending (high to low).
- `brands` (array, optional): Brands as the site names them, for example DOLCE&GABBANA or CLARINS. Several brands are alternatives.
- `filters` (array, optional): Other filters of the site's left column, each as name:value, for example color:Pink, gender:Women's, volume:50 ml, notes:musk, features:Vegan, audience:For adults, fragrance_family:Floral, skin_type:Dry.
- `price_max` (number, optional): Maximum price in AED.
- `price_min` (number, optional): Minimum price in AED.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price: AED.
- `has_next_page` (boolean, required)
- `last_page` (integer | null, optional)
- `total_results` (integer | null, optional): The count of product variants the site says it found. Null when it shows none.

## FAQ

### What does "Search Letoile UAE products" do?

Search the Letoile UAE beauty store (letoile.ae) by free text, with the site's sort (relevance, price low to high, price high to low), its price range in AED, its brand filter and its other filters (colour, gender, volume, notes and more, as the filter's name and value). Returns one page of 16 results: each product's id, URL, name, brand, variant line, price and the struck price before a discount with its discount badge, currency (AED), pictures and stock line ("Sold out"), plus the count the site gives, the last page and whether a next page exists. A sold-out product has no price. When nothing matches, items is empty.

### How do I automatically search Letoile UAE products on letoile.ae?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/search-products

### Is there a letoile.ae API to search Letoile UAE products?

You do not need one. "Search Letoile UAE products" drives the real letoile.ae pages in a browser, so it works whether or not letoile.ae offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, last_page, has_next_page, total_results.

### Do I need to be logged in to letoile.ae?

No. It only uses pages of letoile.ae that are reachable without signing in.

### Does it change anything on letoile.ae, or only read data?

It only reads. It looks things up on letoile.ae and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/letoile.ae/search-products
