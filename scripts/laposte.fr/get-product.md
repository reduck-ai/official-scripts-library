# Get La Poste shop product

Automatically get La Poste shop product on laposte.fr. Read one product of the laposte.fr shop (La Poste's own stamps and supplies, or a marketplace seller's item) from its URL, as its page shows it: name, brand, price and the price before a discount with its badge, stock line, seller and the seller's rating, delivery line and whether delivery is free, badges, description and the pictures of its gallery, in euros. Take the URL from Search La Poste shop products. A product that no longer exists fails with cause "not_found". When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: laposte.fr
- Address: `reduck/laposte.fr/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/laposte.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/laposte.fr/get-product
```

## Input

- `url` (string, required): The product page on www.laposte.fr, as Search La Poste shop products returns it (…/p/<id>).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: a product page shows no product rating, only the seller's.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the shop names no delivery place; its delivery is one promise for France.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: a product page shows no product review count.
- `shipping_price` (number | null, required): 0 when the page marks delivery as free, else null: the page shows no delivery price.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional): The marketplace seller's name, when the page links to its shop. Null for La Poste's own products.
- `sold_by` (string | null, optional): The seller line as the page writes it, for example "Vendu et expédié par La Poste".
- `list_price` (number | null, optional)
- `price_info` (string | null, optional): The line under the price, for example "Prix unitaire TTC".
- `price_text` (string | null, optional)
- `seller_url` (string | null, optional)
- `description` (string | null, optional)
- `seller_rating` (string | null, optional): The seller's rating as shown, for example "3.67/5".
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)
- `seller_review_count` (integer | null, optional)

## FAQ

### What does "Get La Poste shop product" do?

Read one product of the laposte.fr shop (La Poste's own stamps and supplies, or a marketplace seller's item) from its URL, as its page shows it: name, brand, price and the price before a discount with its badge, stock line, seller and the seller's rating, delivery line and whether delivery is free, badges, description and the pictures of its gallery, in euros. Take the URL from Search La Poste shop products. A product that no longer exists fails with cause "not_found". When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get La Poste shop product on laposte.fr?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/get-product

### Is there a laposte.fr API to get La Poste shop product?

You do not need one. "Get La Poste shop product" drives the real laposte.fr pages in a browser, so it works whether or not laposte.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, badges, images, rating, seller, sold_by, currency, delivery, ships_to, condition, list_price, price_info, price_text, seller_url, description, availability, review_count, seller_rating, discount_label, shipping_price, list_price_text, seller_review_count.

### Do I need to be logged in to laposte.fr?

No. It only uses pages of laposte.fr that are reachable without signing in.

### Does it change anything on laposte.fr, or only read data?

It only reads. It looks things up on laposte.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/laposte.fr/get-product
