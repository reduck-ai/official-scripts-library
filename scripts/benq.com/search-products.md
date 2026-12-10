# Search BenQ US products

Automatically search BenQ US products on benq.com. Search the products of the BenQ US site (benq.com/en-us) by free-text query, with the site's product category and subcategory filters (from categories, for example Monitor then Gaming) and its sort (relevance, newest, a-z, z-a). Returns up to limit products in page order, each with its name, URL, SKU, category line, description and picture, the categories the search offers with their counts, the total count, and complete. The search results of benq.com show no price, stock or rating: those fields are null; get-product gives them. A query with no product returns an empty list. The site returns at most 200 results per search.

- Site: benq.com
- Address: `reduck/benq.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `sort` (string, optional): The order of the results: relevance (the default), newest, a-z or z-a by name.
- `limit` (integer, optional): Most results to return. The site returns at most 200 per search.
- `category` (string, optional): A product category of the search, by its label from categories (for example Monitor). Omit for every product.
- `subcategory` (string, optional): A subcategory of category, by its label from categories[].subcategories (for example Gaming). Needs category.

## Output

- `url` (string, required)
- `items` (array, required): The products in page order.
- `query` (string, required)
- `total` (integer, required): The count of products the page states for the search and its filters.
- `complete` (boolean, required): False when limit stopped the list before the last result.
- `categories` (array, required): The product categories the page offers for this search, with their subcategories and counts.

## FAQ

### What does "Search BenQ US products" do?

Search the products of the BenQ US site (benq.com/en-us) by free-text query, with the site's product category and subcategory filters (from categories, for example Monitor then Gaming) and its sort (relevance, newest, a-z, z-a). Returns up to limit products in page order, each with its name, URL, SKU, category line, description and picture, the categories the search offers with their counts, the total count, and complete. The search results of benq.com show no price, stock or rating: those fields are null; get-product gives them. A query with no product returns an empty list. The site returns at most 200 results per search.

### How do I automatically search BenQ US products on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/search-products

### Is there a benq.com API to search BenQ US products?

You do not need one. "Search BenQ US products" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, category, subcategory.

### What does it return?

It returns url, items, query, total, complete, categories.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It only reads. It looks things up on benq.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/search-products
