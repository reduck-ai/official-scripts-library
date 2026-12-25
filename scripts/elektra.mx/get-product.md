# Get Elektra product

Automatically get Elektra product on elektra.mx. Read one product page of elektra.mx (Mexico, in Spanish) from its URL or its id: name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock or delivery line, home delivery with its date, store pickup, badges, category, EAN, description, specifications and every variant (size, color) with its own price and stock. Delivery is for the Mexican postcode of zipCode, 14000 (Mexico City) by default, and ships_to names it as the page does. shipping_price is 0 when the page shows its free-delivery badge, and null otherwise, as the page then gives no delivery price. availability, delivery and pickup are null when Elektra's own stock lookup does not answer. Elektra shows no rating and no reviews. A product that is out of stock returns with a null price and the page's own line. A product that no longer exists is refused.

- Site: elektra.mx
- Address: `reduck/elektra.mx/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elektra.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elektra.mx/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products returns it. Give url or id.
- `url` (string, optional): The product's page, as search-products returns it (https://www.elektra.mx/<name>/p). Give url or id.
- `zipCode` (string, optional): The Mexican postcode to deliver to, as the site's place picker takes it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: Elektra shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `installments` (string | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Elektra product" do?

Read one product page of elektra.mx (Mexico, in Spanish) from its URL or its id: name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock or delivery line, home delivery with its date, store pickup, badges, category, EAN, description, specifications and every variant (size, color) with its own price and stock. Delivery is for the Mexican postcode of zipCode, 14000 (Mexico City) by default, and ships_to names it as the page does. shipping_price is 0 when the page shows its free-delivery badge, and null otherwise, as the page then gives no delivery price. availability, delivery and pickup are null when Elektra's own stock lookup does not answer. Elektra shows no rating and no reviews. A product that is out of stock returns with a null price and the page's own line. A product that no longer exists is refused.

### How do I automatically get Elektra product on elektra.mx?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/get-product

### Is there a elektra.mx API to get Elektra product?

You do not need one. "Get Elektra product" drives the real elektra.mx pages in a browser, so it works whether or not elektra.mx offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, sku, url, name, brand, price, badges, images, pickup, rating, seller, category, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, installments, review_count, shipping_price, specifications.

### Do I need to be logged in to elektra.mx?

No. It only uses pages of elektra.mx that are reachable without signing in.

### Does it change anything on elektra.mx, or only read data?

It only reads. It looks things up on elektra.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elektra.mx/get-product
