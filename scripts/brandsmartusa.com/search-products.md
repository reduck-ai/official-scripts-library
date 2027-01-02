# Search BrandsMart USA products

Automatically search BrandsMart USA products on brandsmartusa.com. Search BrandsMart USA (brandsmartusa.com) by free-text query, with the site's sort (relevance, price low to high, price high to low) and its pages of 24 results. Returns query, page, total_results, has_next_page, currency (USD) and items: url, handle, name, brand, price, list_price (the struck-through price), savings (the "Save $…" label), badges (Sale, Clearance), availability (the card's stock mark), delivery and shipping_price (when the card says Free Shipping), images. Cards show no rating, so rating and review_count are null; get-product gives the product page. An empty items list means the site said "No results". Prices are for the store's online shop in the US.

- Site: brandsmartusa.com
- Address: `reduck/brandsmartusa.com/search-products`
- Updated: 2027-01-01 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brandsmartusa.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price-ascending (low to high), price-descending (high to low).
- `zipCode` (string, optional): A US ZIP code for the site's Free Local Delivery check (served in parts of Florida and Georgia): cards then show the local-delivery line where that ZIP is served.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of results the page states. Null when it states none.

## FAQ

### What does "Search BrandsMart USA products" do?

Search BrandsMart USA (brandsmartusa.com) by free-text query, with the site's sort (relevance, price low to high, price high to low) and its pages of 24 results. Returns query, page, total_results, has_next_page, currency (USD) and items: url, handle, name, brand, price, list_price (the struck-through price), savings (the "Save $…" label), badges (Sale, Clearance), availability (the card's stock mark), delivery and shipping_price (when the card says Free Shipping), images. Cards show no rating, so rating and review_count are null; get-product gives the product page. An empty items list means the site said "No results". Prices are for the store's online shop in the US.

### How do I automatically search BrandsMart USA products on brandsmartusa.com?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/search-products

### Is there a brandsmartusa.com API to search BrandsMart USA products?

You do not need one. "Search BrandsMart USA products" drives the real brandsmartusa.com pages in a browser, so it works whether or not brandsmartusa.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to brandsmartusa.com?

No. It only uses pages of brandsmartusa.com that are reachable without signing in.

### Does it change anything on brandsmartusa.com, or only read data?

It only reads. It looks things up on brandsmartusa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brandsmartusa.com/search-products
