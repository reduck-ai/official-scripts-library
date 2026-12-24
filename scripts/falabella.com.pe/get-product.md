# Get Falabella Peru product

Automatically get Falabella Peru product on falabella.com.pe. Read one product of falabella.com.pe (Falabella's Peruvian store, prices in soles) from its URL or its id (and optionally a variant id): name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the page shows it, the discount badge, pictures, stock and delivery lines in the page's words (the out-of-stock notice, home delivery, pickup, store stock) and the place the page names for them (its default, in Lima), free delivery, condition, rating, review count and the first reviews, colors, sizes, description, specifications and breadcrumb. A product out of stock has no price, as its page shows none. A link that Falabella sends to another product is refused with the product it went to. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

- Site: falabella.com.pe
- Address: `reduck/falabella.com.pe/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/falabella.com.pe/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/get-product
```

## Input

- `id` (string, optional): The product id, from Search Falabella Peru products. Used when url is not given.
- `sku` (string, optional): A variant id (a color or size) of the product, with id.
- `url` (string, optional): The product's URL on falabella.com.pe, as Search Falabella Peru products returns it.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `sku` (string | null, optional): The id of the variant the page shows.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional): The price any shopper pays, in soles: the internet or event price. The price with Falabella's CMR card is cmr_price. Null when the page shows none, as for a product out of stock.
- `sizes` (array, optional)
- `colors` (array, optional)
- `images` (array, optional): The pictures of the gallery, main one first.
- `pickup` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated it.
- `seller` (string | null, optional)
- `reviews` (array, optional): The reviews the page carries first.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line, in the page's words (Despacho a domicilio Llega mañana), for the place of ships_to. Null when the page shows none.
- `ships_to` (string | null, optional): The place the page names for its delivery lines, in its words (Entrega en Cercado De Lima: Falabella's default distrito when none is chosen). Null when the page names none, as for a product out of stock.
- `cmr_price` (number | null, optional): The price when paying with Falabella's CMR card, null when the page shows none.
- `condition` (string | null, optional): The product's condition as its specifications state it. Null when they state none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through normal price, null when the page shows none.
- `description` (string | null, optional)
- `price_texts` (array, optional)
- `store_stock` (string | null, optional)
- `availability` (string | null, optional): In the page's words: the out-of-stock notice, else the home delivery line, else the pickup line, else the store stock line. Null when the page shows none.
- `out_of_stock` (boolean, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says home delivery is free. Null otherwise: the page gives no delivery price before checkout.
- `specifications` (array, optional)

## FAQ

### What does "Get Falabella Peru product" do?

Read one product of falabella.com.pe (Falabella's Peruvian store, prices in soles) from its URL or its id (and optionally a variant id): name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the page shows it, the discount badge, pictures, stock and delivery lines in the page's words (the out-of-stock notice, home delivery, pickup, store stock) and the place the page names for them (its default, in Lima), free delivery, condition, rating, review count and the first reviews, colors, sizes, description, specifications and breadcrumb. A product out of stock has no price, as its page shows none. A link that Falabella sends to another product is refused with the product it went to. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

### How do I automatically get Falabella Peru product on falabella.com.pe?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/get-product

### Is there a falabella.com.pe API to get Falabella Peru product?

You do not need one. "Get Falabella Peru product" drives the real falabella.com.pe pages in a browser, so it works whether or not falabella.com.pe offers an API for this.

### What information do I need to provide?

Optional: id, sku, url.

### What does it return?

It returns id, sku, url, name, size, brand, color, price, sizes, colors, images, pickup, rating, seller, reviews, currency, delivery, ships_to, cmr_price, condition, breadcrumb, list_price, description, price_texts, store_stock, availability, out_of_stock, review_count, discount_label, shipping_price, specifications.

### Do I need to be logged in to falabella.com.pe?

No. It only uses pages of falabella.com.pe that are reachable without signing in.

### Does it change anything on falabella.com.pe, or only read data?

It only reads. It looks things up on falabella.com.pe and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/falabella.com.pe/get-product
