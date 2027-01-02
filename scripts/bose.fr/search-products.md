# Search Bose France products

Automatically search Bose France products on bose.fr. Search Bose's French store (bose.fr) by free-text query, with the store's sort orders and its filters (features, activity, color, on sale). Returns the total the store counts, then up to limit products: those of its Products section in page order, then those of its Accessories section, each with section, name, product id, variant id and color, URL, price and price before a discount in euros, badges (such as Offre spéciale), the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Remis à neuf), rating and review count when the result shows them, and picture, plus the filters the page offers (name and value to pass back in refinements). When the store answers a search with a category page, returns that page's products. The store shows no delivery line in its results, and a rating on few of them: get-product gives both. Nothing found: total 0 and items empty.

- Site: bose.fr
- Address: `reduck/bose.fr/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.fr/search-products
```

## Input

- `query` (string, required): Free-text search query, in French or by model, e.g. "casque" or "soundlink".
- `sort` (string, optional): Sort order the store offers: recommended-for-you (its default), product-name-ascending (A-Z), product-name-descending (Z-A).
- `limit` (integer, optional): Maximum number of products to return, the Products section first, then the Accessories section.
- `zipCode` (string, optional): French postcode to set as the delivery place of the store. The store's result list shows no delivery line for it: get-product with the same zipCode gives the delivery date.
- `refinements` (array, optional): Filters, each as name:value from the filters of an earlier result, e.g. "colorMarketedAs:Noir" or "filterFeatures:Noise Cancelling".

## Output

- `url` (string, required): The page read: the search page, or the category page the store answers the search with.
- `items` (array, required): The Products section in page order, then the Accessories section, up to limit.
- `query` (string, required): The query searched.
- `total` (integer, required): Number of products the store counts for the search, accessories included. 0 when nothing matches.
- `filters` (array, required): Filters the page offers for this search.
- `has_more` (boolean, required): True when the store counts more products than were returned: ask again with a higher limit.

## FAQ

### What does "Search Bose France products" do?

Search Bose's French store (bose.fr) by free-text query, with the store's sort orders and its filters (features, activity, color, on sale). Returns the total the store counts, then up to limit products: those of its Products section in page order, then those of its Accessories section, each with section, name, product id, variant id and color, URL, price and price before a discount in euros, badges (such as Offre spéciale), the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Remis à neuf), rating and review count when the result shows them, and picture, plus the filters the page offers (name and value to pass back in refinements). When the store answers a search with a category page, returns that page's products. The store shows no delivery line in its results, and a rating on few of them: get-product gives both. Nothing found: total 0 and items empty.

### How do I automatically search Bose France products on bose.fr?

Ask an AI agent connected to Reduck to run reduck/bose.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/search-products

### Is there a bose.fr API to search Bose France products?

You do not need one. "Search Bose France products" drives the real bose.fr pages in a browser, so it works whether or not bose.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, zipCode, refinements.

### What does it return?

It returns url, items, query, total, filters, has_more.

### Do I need to be logged in to bose.fr?

No. It only uses pages of bose.fr that are reachable without signing in.

### Does it change anything on bose.fr, or only read data?

It only reads. It looks things up on bose.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.fr/search-products
