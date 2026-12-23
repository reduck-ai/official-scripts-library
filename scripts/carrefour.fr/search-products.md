# Search Carrefour products

Automatically search Carrefour products on carrefour.fr. Search Carrefour.fr products, and get the price, unit price, availability and seller of each result.

- Site: carrefour.fr
- Address: `reduck/carrefour.fr/search-products`
- Updated: 2026-12-22 (v12)
- Author: Reduck AI (reduck)

## About

You get 30 products per page. Use it to compare products or follow prices. To get more on a product, pass its barcode number to the Get Carrefour product script. Prices are in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "lait".
- `page` (integer, optional): Results page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of each item's price, as a code: EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Carrefour products" do?

Search Carrefour.fr by free-text query, one page of 30 at a time: total results and pages, has_next_page, and for each product its barcode number, name, brand, link, price in euros with the struck-through price and unit price, availability, how the buyer gets the offer the card shows (fulfillment), the card's delivery tags ("Retrait 2h Gratuit", "Livraison") with whether pickup and home delivery are offered, category, image, seller, and how many other offers it has. A page past the last returns an empty list. Pass the barcode number to Get Carrefour product for every mode with its availability.

### How do I automatically search Carrefour products on carrefour.fr?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/search-products

### Is there a carrefour.fr API to search Carrefour products?

You do not need one. "Search Carrefour products" drives the real carrefour.fr pages in a browser, so it works whether or not carrefour.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to carrefour.fr?

No. It only uses pages of carrefour.fr that are reachable without signing in.

### Does it change anything on carrefour.fr, or only read data?

It only reads. It looks things up on carrefour.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.fr/search-products
