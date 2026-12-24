# Get Druni product

Automatically get Druni product on druni.es. Read one product of druni.es from its URL (as search-products returns it): its id, name, brand, description, url, price and list_price (the price before a discount, when the product is reduced), currency (EUR), images, rating out of 5, review count and the reviews the page shows, its sizes or shades (variants) with each one's price and stock, and its breadcrumb category. A product with several sizes shows the price of its cheapest size first, as the page does. A link to a page that is gone fails with a not_found error.

- Site: druni.es
- Address: `reduck/druni.es/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/druni.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/druni.es/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.druni.es/bleu-chanel-eau-parfum (the url of a search-products item).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line at the top of the page, with the basket it takes for free delivery.
- `ships_to` (string | null, required): The region the page names, e.g. "España (Península y Baleares)".
- `condition` (string | null, required)
- `availability` (string | null, required): Null: not read yet from the page's words; in_stock gives the stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: delivery is free from 25 EUR of basket and 3.95 EUR below, a price that depends on the basket.
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `category` (array, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Druni product" do?

Read one product of druni.es from its URL (as search-products returns it): its id, name, brand, description, url, price and list_price (the price before a discount, when the product is reduced), currency (EUR), images, rating out of 5, review count and the reviews the page shows, its sizes or shades (variants) with each one's price and stock, and its breadcrumb category. A product with several sizes shows the price of its cheapest size first, as the page does. A link to a page that is gone fails with a not_found error.

### How do I automatically get Druni product on druni.es?

Ask an AI agent connected to Reduck to run reduck/druni.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/get-product

### Is there a druni.es API to get Druni product?

You do not need one. "Get Druni product" drives the real druni.es pages in a browser, so it works whether or not druni.es offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, images, rating, reviews, category, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to druni.es?

No. It only uses pages of druni.es that are reachable without signing in.

### Does it change anything on druni.es, or only read data?

It only reads. It looks things up on druni.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/druni.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/druni.es/get-product
