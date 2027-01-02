# Get a DD Tech product

Automatically get a DD Tech product on ddtech.mx. Read one product of DD Tech (ddtech.mx), a Mexican computer and components store, from its URL or its slug: name, price in Mexican pesos, struck-through price, the stock line ("Disponibles: 9"), the store's labels (Con descuento, Nuevo), category path, its pictures and its description. The store shows no ratings, and its shipping price only in the cart.

- Site: ddtech.mx
- Address: `reduck/ddtech.mx/get-product`
- Updated: 2026-12-29 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ddtech.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/get-product
```

## Input

- `url` (string, optional): The product page, https://ddtech.mx/producto/<slug>, as search-products returns it.
- `slug` (string, optional): The last part of the product's URL, instead of url.

## Output

- `url` (string, required)
- `name` (string, required)
- `slug` (string, required)
- `price` (number | null, required): Price in Mexican pesos, as the page shows it.
- `coupon` (string | null, required): Always null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Always null: the store shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Always null: the page states no condition.
- `list_price` (number | null, required): The struck-through price, null when none.
- `availability` (string | null, required): The stock line, e.g. "Disponibles: 9".
- `review_count` (integer | null, required): Always null: the store shows no reviews.
- `shipping_price` (number | null, required): Null: the store gives the shipping price only in the cart. A free-shipping product shows the badge "Envío gratis" in badges.
- `stock` (integer | null, optional): The units the stock line gives.
- `badges` (array, optional): The labels over the picture, by their text ("Con descuento", "Nuevo", "Envío gratis").
- `category` (array, optional): The breadcrumb, e.g. ["Almacenamiento", "Discos Duros Externos"].
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `shipping_note` (string | null, optional): The page's line on shipping, e.g. that its price shows in the cart.

## FAQ

### What does "Get a DD Tech product" do?

Read one product of DD Tech (ddtech.mx), a Mexican computer and components store, from its URL or its slug: name, price in Mexican pesos, struck-through price, the stock line ("Disponibles: 9"), the store's labels (Con descuento, Nuevo), category path, its pictures and its description. The store shows no ratings, and its shipping price only in the cart.

### How do I automatically get a DD Tech product on ddtech.mx?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/get-product

### Is there a ddtech.mx API to get a DD Tech product?

You do not need one. "Get a DD Tech product" drives the real ddtech.mx pages in a browser, so it works whether or not ddtech.mx offers an API for this.

### What information do I need to provide?

Optional: url, slug.

### What does it return?

It returns url, name, slug, price, stock, badges, coupon, images, rating, category, currency, delivery, ships_to, condition, list_price, price_text, description, availability, review_count, shipping_note, shipping_price.

### Do I need to be logged in to ddtech.mx?

No. It only uses pages of ddtech.mx that are reachable without signing in.

### Does it change anything on ddtech.mx, or only read data?

It only reads. It looks things up on ddtech.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ddtech.mx/get-product
