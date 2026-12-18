# Get Mercado Libre Argentina product

Automatically get Mercado Libre Argentina product on mercadolibre.com.ar. Get a Mercado Libre Argentina (mercadolibre.com.ar) product from its listing id (MLA…) or its link (catalog /p/MLA…, /up/MLAU… or articulo page): name, listing and catalog ids, price and price before the discount in Argentine pesos, discount, condition, sold count, seller, stock line, delivery line, pictures, rating and review count, the reviews the page shows, the other offers line and the main characteristics. A link to a product that does not exist is refused. Run it from Argentina: the site answers for another country elsewhere.

- Site: mercadolibre.com.ar
- Address: `reduck/mercadolibre.com.ar/get-product`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolibre.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/get-product
```

## Input

- `item` (string, required): A listing id (MLA1677337147), a catalog id (MLA38176139 with a /p/ link) or a mercadolibre.com.ar product link, e.g. one search-products returns.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery line of the buy box, e.g. 'Llega gratis el jueves por ser tu primera compra'.
- `condition` (string | null, required): e.g. 'Nuevo', 'Usado', 'Reacondicionado'.
- `availability` (string | null, required): The stock line, e.g. '(+50 disponibles)', else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the delivery line says it is free with no condition; null otherwise.
- `specs` (object, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional): The reviews the page shows.
- `discount` (string | null, optional)
- `offer_id` (string | null, optional): Listing id of the offer in the buy box.
- `sold_text` (string | null, optional): e.g. '+5 mil vendidos'.
- `list_price` (number | null, optional)
- `product_id` (string | null, optional)
- `installments` (string | null, optional)
- `other_offers` (string | null, optional): e.g. '15 productos nuevos desde $ 56.999'.

## FAQ

### What does "Get Mercado Libre Argentina product" do?

Get a Mercado Libre Argentina (mercadolibre.com.ar) product from its listing id (MLA…) or its link (catalog /p/MLA…, /up/MLAU… or articulo page): name, listing and catalog ids, price and price before the discount in Argentine pesos, discount, condition, sold count, seller, stock line, delivery line, pictures, rating and review count, the reviews the page shows, the other offers line and the main characteristics. A link to a product that does not exist is refused. Run it from Argentina: the site answers for another country elsewhere.

### How do I automatically get Mercado Libre Argentina product on mercadolibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/get-product

### Is there a mercadolibre.com.ar API to get Mercado Libre Argentina product?

You do not need one. "Get Mercado Libre Argentina product" drives the real mercadolibre.com.ar pages in a browser, so it works whether or not mercadolibre.com.ar offers an API for this.

### What information do I need to provide?

Required: item.

### What does it return?

It returns url, name, price, specs, images, rating, seller, reviews, currency, delivery, discount, offer_id, condition, sold_text, list_price, product_id, availability, installments, other_offers, review_count, shipping_price.

### Do I need to be logged in to mercadolibre.com.ar?

No. It only uses pages of mercadolibre.com.ar that are reachable without signing in.

### Does it change anything on mercadolibre.com.ar, or only read data?

It only reads. It looks things up on mercadolibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolibre.com.ar/get-product
