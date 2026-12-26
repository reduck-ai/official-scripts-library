# Get a Grain de Malice product

Automatically get a Grain de Malice product on graindemalice.fr. Read one product of the Grain de Malice women's clothing shop (graindemalice.fr) from its URL or its id (the id search-products gives). Returns its name, price, the price before a discount and the discount when shown, currency (EUR), badges (such as "Bonnes affaires"), colour and the other colours with their ids, sizes with whether each can be chosen, pictures, the delivery line ("Livré chez vous dès …"), the rating and review count, and the reviews the page shows. A product that no longer exists fails with a not_found error. The site names no delivery place, so ships_to is null; its free delivery depends on the basket, so shipping_price is null.

- Site: graindemalice.fr
- Address: `reduck/graindemalice.fr/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/graindemalice.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/get-product
```

## Input

- `id` (string, optional): The product id, e.g. 8568187465, as search-products gives it. Used when url is not given.
- `url` (string, optional): The product page, e.g. https://www.graindemalice.fr/fr-fr/p/8568187465.html

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `discount` (string | null, optional)
- `reference` (string | null, optional)
- `list_price` (number | null, optional)

## FAQ

### What does "Get a Grain de Malice product" do?

Read one product of the Grain de Malice women's clothing shop (graindemalice.fr) from its URL or its id (the id search-products gives). Returns its name, price, the price before a discount and the discount when shown, currency (EUR), badges (such as "Bonnes affaires"), colour and the other colours with their ids, sizes with whether each can be chosen, pictures, the delivery line ("Livré chez vous dès …"), the rating and review count, and the reviews the page shows. A product that no longer exists fails with a not_found error. The site names no delivery place, so ships_to is null; its free delivery depends on the basket, so shipping_price is null.

### How do I automatically get a Grain de Malice product on graindemalice.fr?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/get-product

### Is there a graindemalice.fr API to get a Grain de Malice product?

You do not need one. "Get a Grain de Malice product" drives the real graindemalice.fr pages in a browser, so it works whether or not graindemalice.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, color, price, sizes, badges, colors, images, rating, reviews, currency, delivery, discount, ships_to, condition, reference, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to graindemalice.fr?

No. It only uses pages of graindemalice.fr that are reachable without signing in.

### Does it change anything on graindemalice.fr, or only read data?

It only reads. It looks things up on graindemalice.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/graindemalice.fr/get-product
