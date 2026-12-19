# Get Brilliant Earth product

Automatically get Brilliant Earth product on brilliantearth.com. Read one Brilliant Earth product (US store, US dollars) from its URL, as Search Brilliant Earth products returns it: name with its metal, SKU, price and its label (for example "(Setting Only)" on an engagement ring), pictures, delivery line, shipping price, rating and review count, the reviews the page carries, the metal variants with their links and the price difference the page gives for each, and the holiday delivery promise when shown. A link to a page that is no longer a product fails with an error that says where the site went.

- Site: brilliantearth.com
- Address: `reduck/brilliantearth.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brilliantearth.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/get-product
```

## Input

- `url` (string, required): The product page URL, as Search Brilliant Earth products returns it (https://www.brilliantearth.com/...-BE3PL978/).

## Output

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
- `sku` (string | null, optional)
- `metal` (string | null, optional)
- `promo` (string | null, optional): The holiday delivery line above the options, when the page shows one.
- `stock` (string | null, optional): The schema.org availability the page's data declares, for example InStock.
- `reviews` (array, optional)
- `variants` (array, optional)
- `price_text` (string | null, optional)
- `price_label` (string | null, optional)

## FAQ

### What does "Get Brilliant Earth product" do?

Read one Brilliant Earth product (US store, US dollars) from its URL, as Search Brilliant Earth products returns it: name with its metal, SKU, price and its label (for example "(Setting Only)" on an engagement ring), pictures, delivery line, shipping price, rating and review count, the reviews the page carries, the metal variants with their links and the price difference the page gives for each, and the holiday delivery promise when shown. A link to a page that is no longer a product fails with an error that says where the site went.

### How do I automatically get Brilliant Earth product on brilliantearth.com?

Ask an AI agent connected to Reduck to run reduck/brilliantearth.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/get-product

### Is there a brilliantearth.com API to get Brilliant Earth product?

You do not need one. "Get Brilliant Earth product" drives the real brilliantearth.com pages in a browser, so it works whether or not brilliantearth.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, metal, price, promo, stock, images, rating, reviews, currency, delivery, variants, condition, price_text, price_label, availability, review_count, shipping_price.

### Do I need to be logged in to brilliantearth.com?

No. It only uses pages of brilliantearth.com that are reachable without signing in.

### Does it change anything on brilliantearth.com, or only read data?

It only reads. It looks things up on brilliantearth.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brilliantearth.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brilliantearth.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brilliantearth.com/get-product
