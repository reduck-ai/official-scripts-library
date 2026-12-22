# Get Euronics Italy product

Automatically get Euronics Italy product on euronics.it. Read one euronics.it product page, from its link or its numeric product id (as Search Euronics Italy products returns them): name, brand, category, price and currency, crossed-out previous price, recommended price (prezzo consigliato), pictures, online purchase line with its delivery price, pickup line, rating and review count with the reviews the page shows, description and EAN. A product that does not exist fails with cause "not_found".

- Site: euronics.it
- Address: `reduck/euronics.it/get-product`
- Updated: 2026-12-21 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.it/get-product
```

## Input

- `id` (string, optional): The numeric product id, when no link is given.
- `url` (string, optional): A euronics.it product page link, ending in /<id>.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `pickup` (string | null, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)
- `recommended_price` (number | null, optional)

## FAQ

### What does "Get Euronics Italy product" do?

Read one euronics.it product page, from its link or its numeric product id (as Search Euronics Italy products returns them): name, brand, category, price and currency, crossed-out previous price, recommended price (prezzo consigliato), pictures, online purchase line with its delivery price, pickup line, rating and review count with the reviews the page shows, description and EAN. A product that does not exist fails with cause "not_found".

### How do I automatically get Euronics Italy product on euronics.it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/get-product

### Is there a euronics.it API to get Euronics Italy product?

You do not need one. "Get Euronics Italy product" drives the real euronics.it pages in a browser, so it works whether or not euronics.it offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, images, pickup, rating, seller, category, currency, delivery, ships_to, condition, list_price, price_text, description, availability, review_count, stock_status, shipping_price, list_price_text, recommended_price.

### Do I need to be logged in to euronics.it?

No. It only uses pages of euronics.it that are reachable without signing in.

### Does it change anything on euronics.it, or only read data?

It only reads. It looks things up on euronics.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.it/get-product
