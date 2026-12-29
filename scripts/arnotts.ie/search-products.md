# Search Arnotts products

Automatically search Arnotts products on arnotts.ie. Search Arnotts (arnotts.ie), the Dublin department store, by free text, with the shop's own sort orders, price band and filters (category, brand, type, color). Returns one page of up to 48 products, each with its number, link, name, brand, price and price before the reduction, recommended price, coupon (a further saving the card promises, such as an extra 15% off at checkout), currency, picture, badges, rating and stock status, with the total number of results and the filters the shop offers for this search. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds); no other country is served. The result cards show no delivery line and no review count: Get Arnotts product gives them. For a brand's name or a product number, the shop can open the brand's page or the product itself: the result then holds what that page sells. For a few words, such as sofa, it opens a brand's page that lists no product: the search then fails with an error that gives that page's link. A search with no match returns an empty list.

- Site: arnotts.ie
- Address: `reduck/arnotts.ie/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arnotts.ie/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/search-products
```

## Input

- `query` (string, required): What to search for.
- `page` (integer, optional): Page of results, each of limit products.
- `sort` (string, optional): The shop's sort order. Default: its own ranking for the search.
- `limit` (integer, optional): Products a page. The shop shows 48.
- `country` (string, optional): Where to deliver, as the site's delivery location picker offers it: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds).
- `price_max` (number, optional): Highest price, in the store's currency.
- `price_min` (number, optional): Lowest price, in the store's currency.
- `refinements` (array, optional): The shop's filters, each as the value given in refinements of an earlier result, for example "refinementDivision:Haircare". Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required): The page read. A brand's or a product's page when the shop answers the search with it.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `ships_to` (string | null, optional): The delivery location the page names: "IE (€)" for Ireland, "NI (£)" for Northern Ireland.
- `refinements` (array, optional): The filters the shop offers for this search.
- `total_results` (integer | null, optional): Null when the page gives no count, as a brand's own page.

## FAQ

### What does "Search Arnotts products" do?

Search Arnotts (arnotts.ie), the Dublin department store, by free text, with the shop's own sort orders, price band and filters (category, brand, type, color). Returns one page of up to 48 products, each with its number, link, name, brand, price and price before the reduction, recommended price, coupon (a further saving the card promises, such as an extra 15% off at checkout), currency, picture, badges, rating and stock status, with the total number of results and the filters the shop offers for this search. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds); no other country is served. The result cards show no delivery line and no review count: Get Arnotts product gives them. For a brand's name or a product number, the shop can open the brand's page or the product itself: the result then holds what that page sells. For a few words, such as sofa, it opens a brand's page that lists no product: the search then fails with an error that gives that page's link. A search with no match returns an empty list.

### How do I automatically search Arnotts products on arnotts.ie?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/search-products

### Is there a arnotts.ie API to search Arnotts products?

You do not need one. "Search Arnotts products" drives the real arnotts.ie pages in a browser, so it works whether or not arnotts.ie offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, ships_to, refinements, has_next_page, total_results.

### Do I need to be logged in to arnotts.ie?

No. It only uses pages of arnotts.ie that are reachable without signing in.

### Does it change anything on arnotts.ie, or only read data?

It only reads. It looks things up on arnotts.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arnotts.ie/search-products
