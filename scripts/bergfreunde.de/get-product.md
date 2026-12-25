# Get Bergfreunde product

Automatically get Bergfreunde product on bergfreunde.de. Read one product of bergfreunde.de (Germany) from its URL: id (article number), url, name, brand, price and its label, list_price (struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour with its discount badge, the sizes (available false when the page strikes a size out), availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else null: below the free-delivery threshold the page gives no figure) with its label, rating, review_count, the reviews the page lists (author and stars), description and GTIN. ships_to is null: the shop gives one delivery promise for Germany. A link that is not a product page fails with an error that names the page it opened.

- Site: bergfreunde.de
- Address: `reduck/bergfreunde.de/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/get-product
```

## Input

- `url` (string, required): The product's URL on www.bergfreunde.de, as search-products gives it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `stock` (string | null, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `shipping_label` (string | null, optional)
- `list_price_label` (string | null, optional)
- `lowest_30_days_label` (string | null, optional)

## FAQ

### What does "Get Bergfreunde product" do?

Read one product of bergfreunde.de (Germany) from its URL: id (article number), url, name, brand, price and its label, list_price (struck-through price), the 30-day best price line, currency (EUR), the gallery images, the selected colour, every colour with its discount badge, the sizes (available false when the page strikes a size out), availability (the stock line, else the delivery time), delivery (the delivery-time line), shipping_price (0 when the page says delivery is free, else null: below the free-delivery threshold the page gives no figure) with its label, rating, review_count, the reviews the page lists (author and stars), description and GTIN. ships_to is null: the shop gives one delivery promise for Germany. A link that is not a product page fails with an error that names the page it opened.

### How do I automatically get Bergfreunde product on bergfreunde.de?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/get-product

### Is there a bergfreunde.de API to get Bergfreunde product?

You do not need one. "Get Bergfreunde product" drives the real bergfreunde.de pages in a browser, so it works whether or not bergfreunde.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, color, price, sizes, stock, colors, images, rating, reviews, currency, delivery, ships_to, condition, list_price, description, price_label, availability, review_count, shipping_label, shipping_price, list_price_label, lowest_30_days_label.

### Do I need to be logged in to bergfreunde.de?

No. It only uses pages of bergfreunde.de that are reachable without signing in.

### Does it change anything on bergfreunde.de, or only read data?

It only reads. It looks things up on bergfreunde.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.de/get-product
