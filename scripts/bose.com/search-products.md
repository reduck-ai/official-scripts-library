# Search Bose US products

Automatically search Bose US products on bose.com. Search Bose's US store (bose.com) by free-text query, with the store's sort orders and its filters (features, activity, color, new...). Returns the total the store counts, the products of the Products section in page order up to limit, then the Accessories section, each with section, name, product id, variant id and color, URL, price and price before the discount in USD, deal label and amount off, the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Refurbished) and picture, plus the filters the page offers (name and value to pass back in refinements). When the store answers a search with a category page (refurbished, sale, soundbar), returns that page's products. The store shows no delivery line in its results: get-product gives it for a ZIP code. Nothing found: total 0 and items empty.

- Site: bose.com
- Address: `reduck/bose.com/search-products`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "headphones".
- `sort` (string, optional): Sort order the store offers: default (Recommended for you), product-name-ascending (A-Z), product-name-descending (Z-A).
- `limit` (integer, optional): Maximum number of products of the Products section to return (the Accessories section comes in full).
- `zipCode` (string, optional): US ZIP code to set as the delivery place of the store. The store's result list shows no delivery line for it: get-product with the same zipCode gives the delivery date.
- `refinements` (array, optional): Filters, each as name:value from the filters of an earlier result, e.g. "colorMarketedAs:Black" or "filterFeatures:Noise Cancelling".

## Output

- `url` (string, required): The page read: the search page, or the category page the store answers the search with.
- `items` (array, required): Products section in page order (up to limit), then the Accessories section.
- `query` (string, required): The query searched.
- `total` (integer, required): Number of products the store counts for the search (Products and Accessories sections). 0 when nothing matches.
- `filters` (array, required): Filters the page offers for this search.
- `has_more` (boolean, required): True when the Products section holds more products than were returned.

## FAQ

### What does "Search Bose US products" do?

Search Bose's US store (bose.com) by free-text query, with the store's sort orders and its filters (features, activity, color, new...). Returns the total the store counts, the products of the Products section in page order up to limit, then the Accessories section, each with section, name, product id, variant id and color, URL, price and price before the discount in USD, deal label and amount off, the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Refurbished) and picture, plus the filters the page offers (name and value to pass back in refinements). When the store answers a search with a category page (refurbished, sale, soundbar), returns that page's products. The store shows no delivery line in its results: get-product gives it for a ZIP code. Nothing found: total 0 and items empty.

### How do I automatically search Bose US products on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/search-products

### Is there a bose.com API to search Bose US products?

You do not need one. "Search Bose US products" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, zipCode, refinements.

### What does it return?

It returns url, items, query, total, filters, has_more.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/search-products
