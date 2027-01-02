# Search Datart products

Automatically search Datart products on datart.cz. Search datart.cz (Czech electronics shop) by free text, with the sort orders the site offers and paging by 24. Returns one page of results: each product's name, URL, code, brand, price, the struck-through price with its label and the lowest price of the last 30 days, the saving, the discount code flag ("20 % SLEVA"; the product's page gives the code), picture, rating and review count, flags as the card shows them (free delivery, extended warranty), condition and price new of a second-hand item, the e-shop stock line, the delivery date and the stock in Datart's stores. Prices are in Czech crowns (CZK). For some queries Datart answers with a category page (a brand or a product line): the results are then the products of that page. For a very broad query (vysavac) it answers with a page of categories and no product: the run is refused and names the categories to search for. An empty list means Datart found nothing.

- Site: datart.cz
- Address: `reduck/datart.cz/search-products`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/datart.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/datart.cz/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "sluchátka sony".
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the tabs above the results: relevance (Dle relevance / Doporučujeme), cheapest (Nejlevnější), most_expensive (Nejdražší), best_selling (Nejprodávanější), biggest_discount (Nejvyšší slevy).

## Output

- `url` (string, required): The page the browser ended on: the search, or the category page Datart answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Datart products" do?

Search datart.cz (Czech electronics shop) by free text, with the sort orders the site offers and paging by 24. Returns one page of results: each product's name, URL, code, brand, price, the struck-through price with its label and the lowest price of the last 30 days, the saving, the discount code flag ("20 % SLEVA"; the product's page gives the code), picture, rating and review count, flags as the card shows them (free delivery, extended warranty), condition and price new of a second-hand item, the e-shop stock line, the delivery date and the stock in Datart's stores. Prices are in Czech crowns (CZK). For some queries Datart answers with a category page (a brand or a product line): the results are then the products of that page. For a very broad query (vysavac) it answers with a page of categories and no product: the run is refused and names the categories to search for. An empty list means Datart found nothing.

### How do I automatically search Datart products on datart.cz?

Ask an AI agent connected to Reduck to run reduck/datart.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/search-products

### Is there a datart.cz API to search Datart products?

You do not need one. "Search Datart products" drives the real datart.cz pages in a browser, so it works whether or not datart.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to datart.cz?

No. It only uses pages of datart.cz that are reachable without signing in.

### Does it change anything on datart.cz, or only read data?

It only reads. It looks things up on datart.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/datart.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/datart.cz/search-products
