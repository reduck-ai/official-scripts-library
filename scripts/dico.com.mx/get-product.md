# Get Muebles Dico product

Automatically get Muebles Dico product on dico.com.mx. Read one product page of Muebles Dico (dico.com.mx) from its URL, or from its URL key and regional store: name, product code, price to pay with the struck-through special and regular prices and their labels as the page writes them, currency (MXN), gallery pictures, the delivery-time line, rating and review count when someone rated it, what the set includes, colour variants with their links, features, description, attributes (colour, material) and the dimension tables. A product that no longer exists fails with a not_found error.

- Site: dico.com.mx
- Address: `reduck/dico.com.mx/get-product`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dico.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/get-product
```

## Input

- `url` (string, optional): The product page on dico.com.mx, as search-products returns it (https://www.dico.com.mx/df/sala-castell-gris.html).
- `store` (string, optional): The regional store of dico.com.mx, as the site's city picker sets it: df (CDMX, Estado de México, Hidalgo, Morelos and others) or oriente (Chiapas, Guerrero and others). Prices can differ between stores. Used with url_key; a url keeps its own store.
- `url_key` (string, optional): The product's URL key (sala-castell-gris), used with store when url is not given.

## Output

- `sku` (string | null, required)
- `url` (string, required): The product page, in the form Get Muebles Dico product takes.
- `name` (string, required)
- `price` (number | null, required): The price to pay, in MXN, as the page shows it last (the liquidation or special price).
- `images` (array, required): The pictures of the gallery, main one first, at the size the page draws.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery-time line, in the page's words. Null when none.
- `ships_to` (null, required): Null: the page names no delivery place; prices are those of the regional store.
- `condition` (null, required)
- `availability` (string | null, required): The page's delivery-time line ("Tiempo de entrega: 21 días"), the only stock or delivery line it shows. Null when none.
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the site shows no delivery price before checkout.
- `store` (string, optional)
- `colors` (array, optional)
- `url_key` (string | null, optional)
- `features` (array, optional)
- `includes` (string | null, optional): What the set includes, as the page writes it.
- `attributes` (array, optional)
- `dimensions` (array, optional): The tables of the Dimensiones section, each as rows of cells.
- `list_price` (number | null, optional): The struck-through price just before the price ("Precio Especial"). Null when none.
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional): The label above the price, as the page writes it ("-12% OFF Precio Liquidación").
- `normal_price` (number | null, optional): The struck-through regular price ("Normal"). Null when none.
- `list_price_label` (string | null, optional)
- `normal_price_label` (string | null, optional)

## FAQ

### What does "Get Muebles Dico product" do?

Read one product page of Muebles Dico (dico.com.mx) from its URL, or from its URL key and regional store: name, product code, price to pay with the struck-through special and regular prices and their labels as the page writes them, currency (MXN), gallery pictures, the delivery-time line, rating and review count when someone rated it, what the set includes, colour variants with their links, features, description, attributes (colour, material) and the dimension tables. A product that no longer exists fails with a not_found error.

### How do I automatically get Muebles Dico product on dico.com.mx?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/get-product

### Is there a dico.com.mx API to get Muebles Dico product?

You do not need one. "Get Muebles Dico product" drives the real dico.com.mx pages in a browser, so it works whether or not dico.com.mx offers an API for this.

### What information do I need to provide?

Optional: url, store, url_key.

### What does it return?

It returns sku, url, name, price, store, colors, images, rating, url_key, currency, delivery, features, includes, ships_to, condition, attributes, dimensions, list_price, product_id, description, price_label, availability, normal_price, review_count, shipping_price, list_price_label, normal_price_label.

### Do I need to be logged in to dico.com.mx?

No. It only uses pages of dico.com.mx that are reachable without signing in.

### Does it change anything on dico.com.mx, or only read data?

It only reads. It looks things up on dico.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dico.com.mx/get-product
