# Get Deloox.nl product

Automatically get Deloox.nl product on deloox.nl. Read one Deloox.nl product page from its link or its product number: name, brand, price in euros, stock or delivery time, pictures, rating and all its reviews, every size or colour with its own price, stock and link, set contents, description, characteristics, scent notes, ingredients and EAN. The price is that of the size the link opens. A sold-out product has no price, as the shop then shows none. The shop states no condition and shows only from which order amount delivery is free, so shipping_price is null and delivery gives that condition. A product that no longer exists is refused, and so is a link that the shop sends to another product. Delivery is to the Netherlands, or to Belgium with country BE.

- Site: deloox.nl
- Address: `reduck/deloox.nl/get-product`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deloox.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deloox.nl/get-product
```

## Input

- `id` (string, optional): The product number (Artikelnummer), such as id from search-products. Give url or id.
- `url` (string, optional): The product's link on www.deloox.nl, such as url from search-products. Give url or id.
- `country` (string, optional): Delivery country: NL (the default) or BE, the two that Deloox.nl offers. Another country is refused.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when sold out: the shop then shows no price.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery time and the shop's condition for free delivery. Null when sold out.
- `ships_to` (string | null, required): The delivery country, as the shop's country picker names it.
- `variants` (array, required): Every size, colour or set of the product, the one read included.
- `condition` (string | null, required): Null: the shop states none.
- `availability` (string | null, required): The delivery time ("Levertijd: 1-2 werkdagen") or "Tijdelijk uitverkocht" (sold out), in the shop's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page only shows from which order amount delivery is free, in delivery.
- `gtin` (string | null, optional)
- `size` (string | null, optional): The size of the product read, such as "60 ml".
- `type` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The marks on the picture, by the shop's own names, such as vegan or parabenFree.
- `colour` (string | null, optional)
- `warnings` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `directions` (string | null, optional)
- `list_price` (number | null, optional): Null when the page shows none.
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `set_contents` (array, optional)
- `fragrance_notes` (object, optional)

## FAQ

### What does "Get Deloox.nl product" do?

Read one Deloox.nl product page from its link or its product number: name, brand, price in euros, stock or delivery time, pictures, rating and all its reviews, every size or colour with its own price, stock and link, set contents, description, characteristics, scent notes, ingredients and EAN. The price is that of the size the link opens. A sold-out product has no price, as the shop then shows none. The shop states no condition and shows only from which order amount delivery is free, so shipping_price is null and delivery gives that condition. A product that no longer exists is refused, and so is a link that the shop sends to another product. Delivery is to the Netherlands, or to Belgium with country BE.

### How do I automatically get Deloox.nl product on deloox.nl?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/get-product

### Is there a deloox.nl API to get Deloox.nl product?

You do not need one. "Get Deloox.nl product" drives the real deloox.nl pages in a browser, so it works whether or not deloox.nl offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, gtin, name, size, type, brand, price, badges, colour, images, rating, reviews, currency, delivery, ships_to, variants, warnings, condition, attributes, breadcrumb, directions, list_price, description, ingredients, availability, review_count, set_contents, shipping_price, fragrance_notes.

### Do I need to be logged in to deloox.nl?

No. It only uses pages of deloox.nl that are reachable without signing in.

### Does it change anything on deloox.nl, or only read data?

It only reads. It looks things up on deloox.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deloox.nl/get-product
