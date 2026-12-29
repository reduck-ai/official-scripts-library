# Search Appliances Direct products

Automatically search Appliances Direct products on appliancesdirect.co.uk. Search appliancesdirect.co.uk (UK) by free text, with its sort orders, a price range and its filters (brand, colour, condition, product type and more). Returns one page of products: url (which Get Appliances Direct product takes), id, sku, name, brand, price in pounds, list_price and saving when the card shows a saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability (stock and first delivery day), rating and review_count, condition (the grade of a refurbished product), delivery and shipping_price, badges and features. For a generic search such as "washing machine", the site opens its category page: the products are then those of that category (24 a page, else 20), url and heading say which, and filters is empty. A price range or a filter keeps the results of the search itself. When nothing matches closely, the site gives its nearest products rather than none. The cards name no price for paid delivery: shipping_price is then null, and Get Appliances Direct product gives it, for a postcode too.

- Site: appliancesdirect.co.uk
- Address: `reduck/appliancesdirect.co.uk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesdirect.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/search-products
```

## Input

- `query` (string, required): What to search for: a kind of product, a brand, a model or a SKU.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default; a category page then keeps its own order, popularity), price_asc, price_desc, name, saving (highest first), popularity.
- `limit` (integer, optional): The most products to return, from the top of the page. A page holds 20 or 24.
- `filters` (array, optional): Filters as id:value, from filters of an earlier search, for example "Brand:Bosch" or "Condition:New". Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price, in pounds.
- `price_min` (number, optional): Lowest price, in pounds.

## Output

- `url` (string, required): The page that shows these products: the search, or the category page the site opens for it.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search. Empty on a category page.
- `heading` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Appliances Direct products" do?

Search appliancesdirect.co.uk (UK) by free text, with its sort orders, a price range and its filters (brand, colour, condition, product type and more). Returns one page of products: url (which Get Appliances Direct product takes), id, sku, name, brand, price in pounds, list_price and saving when the card shows a saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability (stock and first delivery day), rating and review_count, condition (the grade of a refurbished product), delivery and shipping_price, badges and features. For a generic search such as "washing machine", the site opens its category page: the products are then those of that category (24 a page, else 20), url and heading say which, and filters is empty. A price range or a filter keeps the results of the search itself. When nothing matches closely, the site gives its nearest products rather than none. The cards name no price for paid delivery: shipping_price is then null, and Get Appliances Direct product gives it, for a postcode too.

### How do I automatically search Appliances Direct products on appliancesdirect.co.uk?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/search-products

### Is there a appliancesdirect.co.uk API to search Appliances Direct products?

You do not need one. "Search Appliances Direct products" drives the real appliancesdirect.co.uk pages in a browser, so it works whether or not appliancesdirect.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, heading, has_next_page, total_results.

### Do I need to be logged in to appliancesdirect.co.uk?

No. It only uses pages of appliancesdirect.co.uk that are reachable without signing in.

### Does it change anything on appliancesdirect.co.uk, or only read data?

It only reads. It looks things up on appliancesdirect.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesdirect.co.uk/search-products
