# Get JustinGames product

Automatically get JustinGames product on justingames.nl. Read one product of the JustinGames.nl shop (second-hand games and consoles, Netherlands) from its URL, as Search JustinGames products returns it: name, price in euros, the struck-through price before a discount when the page shows one, pictures, description, condition (Tweedehands, Nieuw…) and every row of its specification table in the shop's words. The shop shows no ratings, reviews or delivery line on a product page, so those fields are null. A product that no longer exists fails with cause "not_found".

- Site: justingames.nl
- Address: `reduck/justingames.nl/get-product`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/justingames.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/justingames.nl/get-product
```

## Input

- `url` (string, required): The product's URL, as Search JustinGames products returns it (https://www.justingames.nl/a-<id>/<category>/<name>/).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in euros. Null when it shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no product ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `condition` (string | null, required): The Conditie Product row of the specification table (Tweedehands, Nieuw…). Null when the page has none.
- `availability` (string | null, required): Null: the page shows no stock or delivery line.
- `review_count` (integer | null, required): Null: the shop shows no product reviews.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `specs` (object, optional): Each row of the page's specification table, label to value, in the shop's words.
- `in_stock` (boolean | null, optional): Whether the page's own product data marks the item in stock. Null when it says neither.
- `list_price` (number | null, optional): The struck-through price of the page. Null when there is none.
- `description` (string | null, optional)

## FAQ

### What does "Get JustinGames product" do?

Read one product of the JustinGames.nl shop (second-hand games and consoles, Netherlands) from its URL, as Search JustinGames products returns it: name, price in euros, the struck-through price before a discount when the page shows one, pictures, description, condition (Tweedehands, Nieuw…) and every row of its specification table in the shop's words. The shop shows no ratings, reviews or delivery line on a product page, so those fields are null. A product that no longer exists fails with cause "not_found".

### How do I automatically get JustinGames product on justingames.nl?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/get-product

### Is there a justingames.nl API to get JustinGames product?

You do not need one. "Get JustinGames product" drives the real justingames.nl pages in a browser, so it works whether or not justingames.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, specs, images, rating, currency, delivery, in_stock, condition, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to justingames.nl?

No. It only uses pages of justingames.nl that are reachable without signing in.

### Does it change anything on justingames.nl, or only read data?

It only reads. It looks things up on justingames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/justingames.nl/get-product
