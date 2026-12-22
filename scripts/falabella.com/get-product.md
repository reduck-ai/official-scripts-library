# Get Falabella product

Automatically get Falabella product on falabella.com. Read one product of falabella.com (Falabella's Chilean store, prices in Chilean pesos) from its URL or its id (and optionally a variant id): name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the page shows it, pictures, stock and delivery lines in the page's words (the out-of-stock notice, store stock, home delivery, pickup) for the page's default address, free delivery, condition, rating, review count and the first reviews, colors, sizes, description, specifications and breadcrumb. A link that Falabella sends to another product is refused with the product it went to. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

- Site: falabella.com
- Address: `reduck/falabella.com/get-product`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/falabella.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/falabella.com/get-product
```

## Input

- `id` (string, optional): The product id, from Search Falabella products. Used when url is not given.
- `sku` (string, optional): A variant id (a color or size) of the product, with id.
- `url` (string, optional): The product's URL on falabella.com, as Search Falabella products returns it.

## Output

- `id` (string, required): Falabella's product id.
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required): The price any shopper pays, in Chilean pesos: the internet or event price. The price with Falabella's CMR card is cmr_price.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, in the page's words, for the place of ships_to. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for its delivery lines, in its words (Entrega en Cerrillos: Falabella's default comuna when none is chosen). Null when the page names none.
- `condition` (string | null, required): The product's condition as its specifications state it (Nuevo, Reacondicionado...). Null when they state none.
- `availability` (string | null, required): In the page's words: the out-of-stock notice, else the store stock line (Stock en tienda, the store, the units), else the home delivery line, else the pickup line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the home delivery line says it is free (Envío gratis). Null otherwise: the page gives no delivery price before checkout.
- `sku` (string | null, optional): The id of the variant the page shows.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `pickup` (string | null, optional): The pickup line, in the page's words. Null when the page shows none.
- `seller` (string | null, optional)
- `reviews` (array, optional): The reviews the page shows first (up to 9).
- `cmr_price` (number | null, optional): The price when paying with Falabella's CMR card, null when the page shows none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through normal price, null when the page shows none.
- `description` (string | null, optional)
- `price_texts` (array, optional)
- `out_of_stock` (boolean, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Falabella product" do?

Read one product of falabella.com (Falabella's Chilean store, prices in Chilean pesos) from its URL or its id (and optionally a variant id): name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the page shows it, pictures, stock and delivery lines in the page's words (the out-of-stock notice, store stock, home delivery, pickup) for the page's default address, free delivery, condition, rating, review count and the first reviews, colors, sizes, description, specifications and breadcrumb. A link that Falabella sends to another product is refused with the product it went to. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

### How do I automatically get Falabella product on falabella.com?

Ask an AI agent connected to Reduck to run reduck/falabella.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com/get-product

### Is there a falabella.com API to get Falabella product?

You do not need one. "Get Falabella product" drives the real falabella.com pages in a browser, so it works whether or not falabella.com offers an API for this.

### What information do I need to provide?

Optional: id, sku, url.

### What does it return?

It returns id, sku, url, name, size, brand, color, price, sizes, colors, images, pickup, rating, seller, reviews, currency, delivery, ships_to, cmr_price, condition, breadcrumb, list_price, description, price_texts, availability, out_of_stock, review_count, shipping_price, specifications.

### Do I need to be logged in to falabella.com?

No. It only uses pages of falabella.com that are reachable without signing in.

### Does it change anything on falabella.com, or only read data?

It only reads. It looks things up on falabella.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/falabella.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/falabella.com/get-product
