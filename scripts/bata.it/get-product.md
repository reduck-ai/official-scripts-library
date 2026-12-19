# Get a Bata Italy product

Automatically get a Bata Italy product on bata.it. Read one product of the Italian Bata store (bata.it, served from bata.com/it) from its URL or its id: name, brand, price, list_price (struck-through price), discount, currency (EUR), images, description, the selected color and the others, sizes with whether each can be chosen, in_stock, availability (the store pickup line the page shows), breadcrumbs. Bata shows no ratings or reviews, and no delivery price on the product page, so those fields are null. The url returned is the page the browser ends on. A product that no longer exists fails with cause "not_found". When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: bata.it
- Address: `reduck/bata.it/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bata.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bata.it/get-product
```

## Input

- `id` (string, optional): The product id, as search-products returns it (e.g. 170R_2026_5415191), or the code at the end of a product URL (170R_0015411911310B). Give url or id.
- `url` (string, optional): The product page, as search-products returns it (bata.it or bata.com/it).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get a Bata Italy product" do?

Read one product of the Italian Bata store (bata.it, served from bata.com/it) from its URL or its id: name, brand, price, list_price (struck-through price), discount, currency (EUR), images, description, the selected color and the others, sizes with whether each can be chosen, in_stock, availability (the store pickup line the page shows), breadcrumbs. Bata shows no ratings or reviews, and no delivery price on the product page, so those fields are null. The url returned is the page the browser ends on. A product that no longer exists fails with cause "not_found". When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get a Bata Italy product on bata.it?

Ask an AI agent connected to Reduck to run reduck/bata.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/get-product

### Is there a bata.it API to get a Bata Italy product?

You do not need one. "Get a Bata Italy product" drives the real bata.it pages in a browser, so it works whether or not bata.it offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, colors, images, rating, currency, delivery, discount, in_stock, condition, list_price, breadcrumbs, description, availability, review_count, shipping_price.

### Do I need to be logged in to bata.it?

No. It only uses pages of bata.it that are reachable without signing in.

### Does it change anything on bata.it, or only read data?

It only reads. It looks things up on bata.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bata.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bata.it/get-product
