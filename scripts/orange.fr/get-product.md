# Get Orange shop product

Automatically get Orange shop product on orange.fr. Read one product of the Orange shop (boutique.orange.fr) from its URL or its id, as Search Orange shop products returns them: its name, brand, pictures, the price shown with the price before the discount, the seller, the delivery and pickup lines, the rating out of 5 with its count, and its EAN. Prices are in euros for a shopper without a plan from Orange. A product that no longer exists fails with cause "not_found". When Orange refuses the browser, the run fails with cause "blocked".

- Site: orange.fr
- Address: `reduck/orange.fr/get-product`
- Updated: 2026-12-16 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/orange.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/orange.fr/get-product
```

## Input

- `id` (string, optional): The product's id from Search Orange shop products, e.g. samsung-galaxy-s25-noir-absolu-128go, for a phone. Give url or id; give url for an accessory.
- `url` (string, optional): The product's page, e.g. https://boutique.orange.fr/mobile/details/samsung-galaxy-s25-noir-absolu-128go

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `storage` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `offer_lines` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Orange shop product" do?

Read one product of the Orange shop (boutique.orange.fr) from its URL or its id, as Search Orange shop products returns them: its name, brand, pictures, the price shown with the price before the discount, the seller, the delivery and pickup lines, the rating out of 5 with its count, and its EAN. Prices are in euros for a shopper without a plan from Orange. A product that no longer exists fails with cause "not_found". When Orange refuses the browser, the run fails with cause "blocked".

### How do I automatically get Orange shop product on orange.fr?

Ask an AI agent connected to Reduck to run reduck/orange.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/get-product

### Is there a orange.fr API to get Orange shop product?

You do not need one. "Get Orange shop product" drives the real orange.fr pages in a browser, so it works whether or not orange.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, images, rating, seller, storage, currency, delivery, condition, list_price, price_text, description, offer_lines, availability, review_count, shipping_price.

### Do I need to be logged in to orange.fr?

No. It only uses pages of orange.fr that are reachable without signing in.

### Does it change anything on orange.fr, or only read data?

It only reads. It looks things up on orange.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/orange.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/orange.fr/get-product
