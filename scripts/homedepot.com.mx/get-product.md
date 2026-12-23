# Get Home Depot México product

Automatically get Home Depot México product on homedepot.com.mx. Read one homedepot.com.mx product from its product link or its SKU: name, brand, model, price and the price before a discount in MXN for the site's default store, pictures, rating, review count, description, the pickup and home delivery options its page shows with their dates and stock lines, and the delivery price. A SKU or link that leads to no product is refused with a clear message.

- Site: homedepot.com.mx
- Address: `reduck/homedepot.com.mx/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/get-product
```

## Input

- `sku` (string, optional): The product's SKU (236954), when the link is not known.
- `url` (string, optional): The product link, as Search Home Depot México products returns it (https://www.homedepot.com.mx/p/...-236954).

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line (Entrega estimada el 21 Dic), with its price line (Entrega en 04870 | Gratis).
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the selected option (31 disponibles), else its first line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free, the price it shows otherwise, null when it shows none.
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `pickup` (string | null, optional): The pickup option as the page writes it (Recoge en tienda Mañana a partir de las 11:00 am Solo 3 disponibles).
- `options` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Home Depot México product" do?

Read one homedepot.com.mx product from its product link or its SKU: name, brand, model, price and the price before a discount in MXN for the site's default store, pictures, rating, review count, description, the pickup and home delivery options its page shows with their dates and stock lines, and the delivery price. A SKU or link that leads to no product is refused with a clear message.

### How do I automatically get Home Depot México product on homedepot.com.mx?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/get-product

### Is there a homedepot.com.mx API to get Home Depot México product?

You do not need one. "Get Home Depot México product" drives the real homedepot.com.mx pages in a browser, so it works whether or not homedepot.com.mx offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, model, price, images, pickup, rating, options, currency, delivery, condition, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to homedepot.com.mx?

No. It only uses pages of homedepot.com.mx that are reachable without signing in.

### Does it change anything on homedepot.com.mx, or only read data?

It only reads. It looks things up on homedepot.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com.mx/get-product
