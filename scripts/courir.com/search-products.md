# Search Courir France products

Automatically search Courir France products on courir.com. Search Courir France (courir.com) by free-text query, with the site's sort orders, a price range and the filters it offers for the search (gender, age group, size, colour, discount, rating). Returns one page of up to 40 products: product id, link, brand, name, gender, category, price in euros and the price before the discount when the card shows one, the discount badge, whether the price is a "from" price, labels, rating, picture and whether it is an outlet product; plus the total count, has_next_page and the filter values with the filter string to pass back. A query with no exact match can still return products the site finds close to it. Texts are in French.

- Site: courir.com
- Address: `reduck/courir.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/courir.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/courir.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example a model (air force 1), a brand or a kind of product (chaussettes).
- `page` (integer, optional): Result page, 40 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: best-match (the site calls it best rated), price-asc (cheapest first), price-desc. Omit for the site's own order (relevance).
- `filters` (array, optional): Filters from facets, each as the filter of a value, for example "genderProduct=FEMME", "subGender=JUNIOR", "size=42", "discountPercentageByLocale=25" or "bvAverageRating=4.6". Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price in euros.
- `price_min` (number, optional): Lowest price in euros.

## Output

- `url` (string, required): The search page with these filters and this sort.
- `page` (integer, required)
- `items` (array, required): Up to 40 products, in the site's order.
- `query` (string, required)
- `facets` (array, required): The filters the site offers for this search. Pass the filter of a value back in filters.
- `currency` (string, required): EUR, the currency of every price.
- `redirect_url` (string | null, required): Set when Courir opened another page than its search for this query. The results are then the products of that page.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products of the search, all pages.

## FAQ

### What does "Search Courir France products" do?

Search Courir France (courir.com) by free-text query, with the site's sort orders, a price range and the filters it offers for the search (gender, age group, size, colour, discount, rating). Returns one page of up to 40 products: product id, link, brand, name, gender, category, price in euros and the price before the discount when the card shows one, the discount badge, whether the price is a "from" price, labels, rating, picture and whether it is an outlet product; plus the total count, has_next_page and the filter values with the filter string to pass back. A query with no exact match can still return products the site finds close to it. Texts are in French.

### How do I automatically search Courir France products on courir.com?

Ask an AI agent connected to Reduck to run reduck/courir.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/search-products

### Is there a courir.com API to search Courir France products?

You do not need one. "Search Courir France products" drives the real courir.com pages in a browser, so it works whether or not courir.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, facets, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to courir.com?

No. It only uses pages of courir.com that are reachable without signing in.

### Does it change anything on courir.com, or only read data?

It only reads. It looks things up on courir.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/courir.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/courir.com/search-products
