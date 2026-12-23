# Get E.Leclerc product

Automatically get E.Leclerc product on e.leclerc. Get the details of one E.Leclerc product from its link or its barcode number.

- Site: e.leclerc
- Address: `reduck/e.leclerc/get-product`
- Updated: 2026-12-22 (v7)
- Author: Reduck AI (reduck)

## About

Use it to read a product of the French store e.leclerc when you have its page link or its barcode. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/e.leclerc/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/e.leclerc/get-product
```

## Input

- `product` (string, required): An e.leclerc product link (https://www.e.leclerc/fp/...) or the product's barcode number, as search-products returns in id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The product's average rating out of 5, unrounded (the page rounds it to one decimal). Null when nobody rated it.
- `currency` (string, required)
- `delivery` (string | null, required): The line of that delivery option, in the page's words, with its price and dates ("Livraison standard OFFERTE - Prévue le 23/12/26"). Null when the page lists none, as for a product sold in stores only.
- `ships_to` (string | null, required): The place the page names for its delivery line. Always null: e.leclerc names none, and gives one delivery promise for France whatever store is chosen.
- `condition` (string | null, required): The condition of the offer of price ("Neuf"). Null when the page sells no offer online, as for a product sold in stores only.
- `availability` (string | null, required): The stock line of the buy box, in the page's words ("En stock", "Disponible en magasin"). Null when it shows none.
- `review_count` (integer | null, required): The number of reviews shown beside the rating. Null when there is none.
- `shipping_price` (number | null, required): The price of the first delivery option the page lists for the offer of price, pickup in an E.Leclerc store left out; 0 when it is free. The page writes it "à partir de" (from) for E.Leclerc's own offers. Null when the page lists no delivery option.
- `brand` (string | null, optional)
- `specs` (object, optional): Labelled product facts, e.g. Marque, Nombre de pièces
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `offer_id` (string | null, optional)
- `image_urls` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `offers_count` (integer, optional)

## FAQ

### What does "Get E.Leclerc product" do?

Read one e.leclerc product by its link or barcode number: price, struck price, seller, stock line, condition, rating and review count, the first delivery option with its price and dates, pictures, specs and description. A product sold in stores only has no seller, condition or delivery.

### How do I automatically get E.Leclerc product on e.leclerc?

Ask an AI agent connected to Reduck to run reduck/e.leclerc/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/e.leclerc/get-product

### Is there a e.leclerc API to get E.Leclerc product?

You do not need one. "Get E.Leclerc product" drives the real e.leclerc pages in a browser, so it works whether or not e.leclerc offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, specs, images, rating, seller, category, currency, delivery, in_stock, offer_id, ships_to, condition, image_urls, list_price, description, availability, offers_count, review_count, shipping_price.

### Do I need to be logged in to e.leclerc?

No. It only uses pages of e.leclerc that are reachable without signing in.

### Does it change anything on e.leclerc, or only read data?

It only reads. It looks things up on e.leclerc and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/e.leclerc/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/e.leclerc/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/e.leclerc/get-product
