# Search Bergfreunde products

Automatically search Bergfreunde products on bergfreunde.de. Search bergfreunde.de (Germany) by free text, with the site's sort orders, one page of up to 72 results at a time. Returns query, page, url (the page the search ended on: a search for a category name such as "rucksack" opens that category's page, whose products are returned; a search that opens one product's page returns that product), title, total_results, has_next_page, currency (EUR) and items: id (article number), url, name, brand, title, category, price and its label as shown ("ab 6,30 €" when variants differ), list_price (struck-through price), discount_label ("10%"), images, colors, rating and review_count. A search with no match returns an empty list. On result cards availability, condition, shipping_price, delivery and ships_to are null: the cards show none of them (Get Bergfreunde product gives them).

- Site: bergfreunde.de
- Address: `reduck/bergfreunde.de/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/search-products
```

## Input

- `query` (string, required): Free-text search query, in German or a brand or product name.
- `page` (integer, optional): Result page, 72 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (Beliebteste, the default), price_asc, price_desc, discount (highest discount), rating (best rated), newest.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bergfreunde products" do?

Search bergfreunde.de (Germany) by free text, with the site's sort orders, one page of up to 72 results at a time. Returns query, page, url (the page the search ended on: a search for a category name such as "rucksack" opens that category's page, whose products are returned; a search that opens one product's page returns that product), title, total_results, has_next_page, currency (EUR) and items: id (article number), url, name, brand, title, category, price and its label as shown ("ab 6,30 €" when variants differ), list_price (struck-through price), discount_label ("10%"), images, colors, rating and review_count. A search with no match returns an empty list. On result cards availability, condition, shipping_price, delivery and ships_to are null: the cards show none of them (Get Bergfreunde product gives them).

### How do I automatically search Bergfreunde products on bergfreunde.de?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/search-products

### Is there a bergfreunde.de API to search Bergfreunde products?

You do not need one. "Search Bergfreunde products" drives the real bergfreunde.de pages in a browser, so it works whether or not bergfreunde.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, title, currency, has_next_page, total_results.

### Do I need to be logged in to bergfreunde.de?

No. It only uses pages of bergfreunde.de that are reachable without signing in.

### Does it change anything on bergfreunde.de, or only read data?

It only reads. It looks things up on bergfreunde.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.de/search-products
