# List Joybuy Germany search filters

Automatically list Joybuy Germany search filters on joybuy.de. List the filters that Joybuy Germany offers for a product search: sorts, categories, brands, attributes and price bands.

- Site: joybuy.de
- Address: `reduck/joybuy.de/list_search_filters`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Run it before a search, to know which filters you can use. The filters change with the query, so give the search you will run. Each value has the form that the search script takes. Names are in German and prices in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.de/list_search_filters`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.de/list_search_filters
```

## Input

- `query` (string, required): Free-text search query. The filters the store offers depend on it.

## Output

- `url` (string, required)
- `query` (string, required)
- `sorts` (array, required): Sort orders: the id is the sort of Search Joybuy products.
- `store` (string, required)
- `brands` (array, required): Brands of the matching products: the id goes in brands of Search Joybuy products.
- `services` (array, required): Service and promotion filters (in stock, JoyExpress, bestsellers, deals, rating): the id goes in services of Search Joybuy products.
- `attributes` (array, required): Product attributes and their values, for example compatible device or noise reduction mode.
- `categories` (array, required): The category tree of the matching products, parents before their children.
- `price_bounds` (object | null, required): Lowest and highest price of the price slider.
- `price_ranges` (array, required): Price bands the store offers, in euros (EUR): min and max go in price_min and price_max.
- `quick_filters` (array, required): The attribute values the store shows as quick filters above the results.
- `total_results` (integer | null, required): Number of products that match the query.

## FAQ

### What does "List Joybuy Germany search filters" do?

List the filters Joybuy Germany (joybuy.de) offers for a product search: sort orders, services and promotions (in stock, JoyExpress, bestsellers, top deals, lightning offers, outlet, 4 stars and up), the category tree, brands, product attributes with their values, quick filters and price bands. Each value is in the form Search Joybuy Germany products takes. The filters depend on the query, so ask for the search you will run. Names are in German, prices in euros (EUR).

### How do I automatically list Joybuy Germany search filters on joybuy.de?

Ask an AI agent connected to Reduck to run reduck/joybuy.de/list_search_filters, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.de/list_search_filters

### Is there a joybuy.de API to list Joybuy Germany search filters?

You do not need one. "List Joybuy Germany search filters" drives the real joybuy.de pages in a browser, so it works whether or not joybuy.de offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, query, sorts, store, brands, services, attributes, categories, price_bounds, price_ranges, quick_filters, total_results.

### Do I need to be logged in to joybuy.de?

No. It only uses pages of joybuy.de that are reachable without signing in.

### Does it change anything on joybuy.de, or only read data?

It only reads. It looks things up on joybuy.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.de/list_search_filters, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.de/list_search_filters

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.de/list_search_filters
