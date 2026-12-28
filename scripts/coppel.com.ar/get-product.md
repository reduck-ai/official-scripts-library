# Get Coppel Argentina product

Automatically get Coppel Argentina product on coppel.com.ar. Read one product of Coppel Argentina (coppel.com.ar) from its link or its product id, as Search Coppel Argentina products returns them: name, brand, product code, price in Argentine pesos, the struck-through price before a discount, whether it is in stock, seller, all its pictures, category path, description and specifications. A product out of stock has a null price. Coppel shows no rating, review, delivery line or delivery price on its product pages, so those fields are null. An unknown link or id fails with cause "not_found".

- Site: coppel.com.ar
- Address: `reduck/coppel.com.ar/get-product`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it. Give url or id.
- `url` (string, optional): The link of the product page, e.g. https://www.coppel.com.ar/heladera-...-654213/p.

## Output

- `id` (string, required)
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
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `specifications` (object, optional)

## FAQ

### What does "Get Coppel Argentina product" do?

Read one product of Coppel Argentina (coppel.com.ar) from its link or its product id, as Search Coppel Argentina products returns them: name, brand, product code, price in Argentine pesos, the struck-through price before a discount, whether it is in stock, seller, all its pictures, category path, description and specifications. A product out of stock has a null price. Coppel shows no rating, review, delivery line or delivery price on its product pages, so those fields are null. An unknown link or id fails with cause "not_found".

### How do I automatically get Coppel Argentina product on coppel.com.ar?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product

### Is there a coppel.com.ar API to get Coppel Argentina product?

You do not need one. "Get Coppel Argentina product" drives the real coppel.com.ar pages in a browser, so it works whether or not coppel.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, images, rating, seller, category, currency, delivery, in_stock, ships_to, condition, reference, breadcrumb, list_price, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to coppel.com.ar?

No. It only uses pages of coppel.com.ar that are reachable without signing in.

### Does it change anything on coppel.com.ar, or only read data?

It only reads. It looks things up on coppel.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com.ar/get-product
