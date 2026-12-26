# Search AmericanTrucks products

Automatically search AmericanTrucks products on americantrucks.com. Search americantrucks.com by free text, with the site's own sort orders and filters. Returns one page of up to 30 results in items: name, URL, item number, brand, category, price in US dollars, the price before a discount, the Sale label, picture, rating, review count, delivery line and its price, and the open box price. price_varies is true when the price depends on a variant: price is then the lowest. delivery and shipping_price are for the postal code in ships_to: zipCode sets it, else the site picks it from the browser's address. shipping_price is 0 when delivery is free, and null when the page gives no amount. A result with no delivery line has null there and in availability: its page says if it is in stock. A search with no match returns an empty list. With include_filters, filters gives the values to narrow the search with (category, brand, price and more), each used as group:value in refinements.

- Site: americantrucks.com
- Address: `reduck/americantrucks.com/search-products`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americantrucks.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/search-products
```

## Input

- `query` (string, required): What to search for: a product, a brand or an item number. The site does not narrow the results to a truck or a year named here: each result's name says which ones it fits.
- `page` (integer, optional): Result page, 30 products each.
- `sort` (string, optional): Sort order, as the site names it.
- `limit` (integer, optional): The most results to return from the page.
- `zipCode` (string, optional): A US postal code to deliver to, for example 10001. The site also takes a Canadian one. Without it, the site picks one from the browser's address.
- `sale_only` (boolean, optional): Sale items only.
- `refinements` (array, optional): Filters as group:value, from filters of an earlier call for the same query, for example Subcategory:Cold Air Intakes or Brand:K&N. One value for each group.
- `open_box_only` (boolean, optional): Only products with an open box offer.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search. The list can be long.
- `fast_delivery_only` (boolean, optional): Only products delivered in 1 to 3 days.
- `featured_brands_only` (boolean, optional): Only the brands the site features.

## Output

- `url` (string, required): The page the results come from. The site can answer a search with one of its category pages.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional)
- `total_results` (integer | null, optional): The number of results the page counts. The site stops counting at 10,000. Null when the page gives none.

## FAQ

### What does "Search AmericanTrucks products" do?

Search americantrucks.com by free text, with the site's own sort orders and filters. Returns one page of up to 30 results in items: name, URL, item number, brand, category, price in US dollars, the price before a discount, the Sale label, picture, rating, review count, delivery line and its price, and the open box price. price_varies is true when the price depends on a variant: price is then the lowest. delivery and shipping_price are for the postal code in ships_to: zipCode sets it, else the site picks it from the browser's address. shipping_price is 0 when delivery is free, and null when the page gives no amount. A result with no delivery line has null there and in availability: its page says if it is in stock. A search with no match returns an empty list. With include_filters, filters gives the values to narrow the search with (category, brand, price and more), each used as group:value in refinements.

### How do I automatically search AmericanTrucks products on americantrucks.com?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/search-products

### Is there a americantrucks.com API to search AmericanTrucks products?

You do not need one. "Search AmericanTrucks products" drives the real americantrucks.com pages in a browser, so it works whether or not americantrucks.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, sale_only, refinements, open_box_only, include_filters, fast_delivery_only, featured_brands_only.

### What does it return?

It returns url, page, items, query, filters, has_next_page, total_results.

### Do I need to be logged in to americantrucks.com?

No. It only uses pages of americantrucks.com that are reachable without signing in.

### Does it change anything on americantrucks.com, or only read data?

It only reads. It looks things up on americantrucks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americantrucks.com/search-products
