# Search Bergfreunde.eu products

Automatically search Bergfreunde.eu products on bergfreunde.eu. Search bergfreunde.eu (the English shop for Europe) by free text, with the site's sort orders, filters and price range, one page of up to 72 results at a time. Returns query, page, url, title, total_results, has_next_page, currency (EUR), items and filters. Each item has id (article number), url, name, brand, title, category, price and its label as shown ("from € 52,46" when variants differ), coupon, list_price (the struck-through price), discount_label ("10%"), images, colors, rating and review_count; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.eu product gives them). coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null on products its terms exclude and when the page shows none. filters lists what the site offers for this search (category, gender, brand, size, colour, rating, only discounted products…), each with the id to pass back in the filters input. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. ships_to is the country the page names. A search for an article number that opens one product's page returns that product. A search or a filter with no match returns an empty list. Past the last page, the shop shows its last page again: page says which one was read.

- Site: bergfreunde.eu
- Address: `reduck/bergfreunde.eu/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.eu/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/search-products
```

## Input

- `query` (string, required): Free-text search query, in English, or a brand, a product name or an article number.
- `page` (integer, optional): Result page, 72 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (Most popular, the default), price_asc, price_desc, discount (highest discount), rating (top ratings), newest.
- `country` (string, optional): Delivery country, as a code. The shop delivers to these countries only. Default: the one the shop shows, Germany.
- `filters` (array, optional): Filters to apply, by their id in the filters output of a search for the same query, for example ["for:men", "colour:blue"]. Two values of one group widen the search, two groups narrow it.
- `max_price` (integer, optional): Highest price, in whole euros.
- `min_price` (integer, optional): Lowest price, in whole euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bergfreunde.eu products" do?

Search bergfreunde.eu (the English shop for Europe) by free text, with the site's sort orders, filters and price range, one page of up to 72 results at a time. Returns query, page, url, title, total_results, has_next_page, currency (EUR), items and filters. Each item has id (article number), url, name, brand, title, category, price and its label as shown ("from € 52,46" when variants differ), coupon, list_price (the struck-through price), discount_label ("10%"), images, colors, rating and review_count; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.eu product gives them). coupon is what the shopper must do to pay less than price: the shop's voucher for opening a customer account, with its minimum order and terms; it is null on products its terms exclude and when the page shows none. filters lists what the site offers for this search (category, gender, brand, size, colour, rating, only discounted products…), each with the id to pass back in the filters input. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. ships_to is the country the page names. A search for an article number that opens one product's page returns that product. A search or a filter with no match returns an empty list. Past the last page, the shop shows its last page again: page says which one was read.

### How do I automatically search Bergfreunde.eu products on bergfreunde.eu?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/search-products

### Is there a bergfreunde.eu API to search Bergfreunde.eu products?

You do not need one. "Search Bergfreunde.eu products" drives the real bergfreunde.eu pages in a browser, so it works whether or not bergfreunde.eu offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, filters, max_price, min_price.

### What does it return?

It returns url, page, items, query, title, filters, currency, has_next_page, total_results.

### Do I need to be logged in to bergfreunde.eu?

No. It only uses pages of bergfreunde.eu that are reachable without signing in.

### Does it change anything on bergfreunde.eu, or only read data?

It only reads. It looks things up on bergfreunde.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.eu/search-products
