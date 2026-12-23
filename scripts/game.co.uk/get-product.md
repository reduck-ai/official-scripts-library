# Get GAME (game.co.uk) product

Automatically get GAME (game.co.uk) product on game.co.uk. Read one GAME UK (game.co.uk) product page from its URL, as Search GAME products and List GAME deals return it. Returns the name, brand, format or variant, price, the price before a discount, the Frasers Plus member price when shown, badges such as "Exclusive Price", every picture, the product code, barcode, breadcrumb and description. availability is "Out of stock" or the release date line when the page shows one, else null: GAME's product page shows no stock or delivery line for an item in stock. GAME shows no ratings or reviews, so rating and review_count are null. A link to a product that no longer exists fails with cause "not_found".

- Site: game.co.uk
- Address: `reduck/game.co.uk/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/game.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/game.co.uk/get-product
```

## Input

- `url` (string, required): A game.co.uk product link, such as the url of a search result: https://www.game.co.uk/nintendo-the-legend-of-zelda-ocarina-of-time-757759#colcode=75775999

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `variant` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `member_price` (number | null, optional)
- `product_code` (string | null, optional)
- `review_count` (number | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)
- `member_price_label` (string | null, optional)

## FAQ

### What does "Get GAME (game.co.uk) product" do?

Read one GAME UK (game.co.uk) product page from its URL, as Search GAME products and List GAME deals return it. Returns the name, brand, format or variant, price, the price before a discount, the Frasers Plus member price when shown, badges such as "Exclusive Price", every picture, the product code, barcode, breadcrumb and description. availability is "Out of stock" or the release date line when the page shows one, else null: GAME's product page shows no stock or delivery line for an item in stock. GAME shows no ratings or reviews, so rating and review_count are null. A link to a product that no longer exists fails with cause "not_found".

### How do I automatically get GAME (game.co.uk) product on game.co.uk?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/get-product

### Is there a game.co.uk API to get GAME (game.co.uk) product?

You do not need one. "Get GAME (game.co.uk) product" drives the real game.co.uk pages in a browser, so it works whether or not game.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, price, badges, images, rating, reviews, variant, currency, delivery, condition, breadcrumb, list_price, price_text, product_id, description, availability, member_price, product_code, review_count, shipping_price, list_price_text, member_price_label.

### Do I need to be logged in to game.co.uk?

No. It only uses pages of game.co.uk that are reachable without signing in.

### Does it change anything on game.co.uk, or only read data?

It only reads. It looks things up on game.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/game.co.uk/get-product
