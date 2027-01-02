# Search 21RUN products

Automatically search 21RUN products on 21run.com. Search 21RUN (21run.com), the running shop for Germany, Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal and Spain, by free text, with the site's sort orders and filters: gender, shoe size, color, brand, product type, price range and sale. Returns one page of up to 32 products, in the order of the shop: id and URL (Get 21RUN product takes both), item number, name, brand, price, the price struck through beside it, color, number of color variants, badges and picture, with the total, the filters of the page and has_next_page. The shop answers many searches with a category or brand page, whose products are then returned, and a search with a single match with that product alone. coupon is the discount code that such a page gives for all its products; a product can have a code that only its own page shows. country picks the store that delivers there, with its language, prices and currency (euros, Swedish kronor or Danish kroner); Germany without it. The shop takes no postcode. Cards show no stock or delivery line: Get 21RUN product gives them. The shop shows no product ratings. A search with no match, or a page after the last one, returns an empty list. Texts are in the language of the store.

- Site: 21run.com
- Address: `reduck/21run.com/search-products`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/21run.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/21run.com/search-products
```

## Input

- `query` (string, required): Free-text search: a product, a brand or an item number.
- `page` (integer, optional): Result page, of 32 products.
- `sort` (string, optional): Sort order: position (recommended), first_stock_date (new), price_low_to_high, price_high_to_low.
- `limit` (integer, optional): Most products to return from the page.
- `country` (string, optional): Country to deliver to, as a code: DE (the default), AT, FR, SE, DK, IE, IT, LU, PT or ES. Austria is served by the German store, and the last five by the store the site calls Europe.
- `filters` (array, optional): Filters as id:value, from the filters of an earlier answer for the same search and country, for example gender:Herren or size_eu:42. Values of one filter are alternatives, different filters all apply.
- `on_sale` (boolean, optional): Only reduced products.
- `price_max` (integer, optional): Highest price, in euros, in every store.
- `price_min` (integer, optional): Lowest price, in euros, in every store.

## Output

- `url` (string, required): The page the shop answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `heading` (string | null, required): The title of that page: the search, or the category or brand the shop opened.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search 21RUN products" do?

Search 21RUN (21run.com), the running shop for Germany, Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal and Spain, by free text, with the site's sort orders and filters: gender, shoe size, color, brand, product type, price range and sale. Returns one page of up to 32 products, in the order of the shop: id and URL (Get 21RUN product takes both), item number, name, brand, price, the price struck through beside it, color, number of color variants, badges and picture, with the total, the filters of the page and has_next_page. The shop answers many searches with a category or brand page, whose products are then returned, and a search with a single match with that product alone. coupon is the discount code that such a page gives for all its products; a product can have a code that only its own page shows. country picks the store that delivers there, with its language, prices and currency (euros, Swedish kronor or Danish kroner); Germany without it. The shop takes no postcode. Cards show no stock or delivery line: Get 21RUN product gives them. The shop shows no product ratings. A search with no match, or a page after the last one, returns an empty list. Texts are in the language of the store.

### How do I automatically search 21RUN products on 21run.com?

Ask an AI agent connected to Reduck to run reduck/21run.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/search-products

### Is there a 21run.com API to search 21RUN products?

You do not need one. "Search 21RUN products" drives the real 21run.com pages in a browser, so it works whether or not 21run.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, on_sale, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, heading, currency, has_next_page, total_results.

### Do I need to be logged in to 21run.com?

No. It only uses pages of 21run.com that are reachable without signing in.

### Does it change anything on 21run.com, or only read data?

It only reads. It looks things up on 21run.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/21run.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/21run.com/search-products
