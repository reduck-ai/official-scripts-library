# Get EE product

Automatically get EE product on ee.co.uk. Read one product of the EE shop (ee.co.uk) from its link or its id (the part after /products/, for example iphone-17-sim-free): its name with the selected colour, the price to pay today in pounds, the saving badge when the page shows one ("Saving £80"), the pictures of its gallery, the stock title ("Available to order") and its dispatch line ("Usually dispatched within 14 days."), the selected options (colour, capacity), the average customer rating and the number of reviews, and the condition when the product is sold as good as new. Phones sold only with a plan (pay monthly, pay as you go) have no product page of this kind: give the link of a SIM-free product or an accessory. A link that leads nowhere throws an error with cause not_found. EE delivers within the United Kingdom only and its product page names no delivery place or price, so those fields are null.

- Site: ee.co.uk
- Address: `reduck/ee.co.uk/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ee.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/get-product
```

## Input

- `url` (string, required): The product's link on ee.co.uk (https://ee.co.uk/products/iphone-17-sim-free), or its id (iphone-17-sim-free), as Search EE products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay today, in pounds, for the selected options.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the stock box ("Free Standard delivery in 1-3 working days"). Null when it shows only a dispatch line.
- `ships_to` (string | null, required): Null: the page names no delivery place; EE delivers in the United Kingdom.
- `condition` (string | null, required)
- `availability` (string | null, required): The stock title of the page ("Available to order", "Last few left").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the stock box's delivery line says delivery is free; null when the page shows no delivery price.
- `saving` (string | null, optional): The saving badge beside the price, as the page writes it ("Saving £80").
- `feefo_sku` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price before a discount, when the page shows one.
- `price_text` (string | null, optional)
- `stock_status` (string | null, optional): EE's code for that stock state (BACK_ORDER), when the page gives one.
- `selected_options` (array, optional)
- `stock_description` (string | null, optional): The line under the stock title ("Usually dispatched within 14 days.", "Free Standard delivery in 1-3 working days").

## FAQ

### What does "Get EE product" do?

Read one product of the EE shop (ee.co.uk) from its link or its id (the part after /products/, for example iphone-17-sim-free): its name with the selected colour, the price to pay today in pounds, the saving badge when the page shows one ("Saving £80"), the pictures of its gallery, the stock title ("Available to order") and its dispatch line ("Usually dispatched within 14 days."), the selected options (colour, capacity), the average customer rating and the number of reviews, and the condition when the product is sold as good as new. Phones sold only with a plan (pay monthly, pay as you go) have no product page of this kind: give the link of a SIM-free product or an accessory. A link that leads nowhere throws an error with cause not_found. EE delivers within the United Kingdom only and its product page names no delivery place or price, so those fields are null.

### How do I automatically get EE product on ee.co.uk?

Ask an AI agent connected to Reduck to run reduck/ee.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/get-product

### Is there a ee.co.uk API to get EE product?

You do not need one. "Get EE product" drives the real ee.co.uk pages in a browser, so it works whether or not ee.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, rating, saving, currency, delivery, ships_to, condition, feefo_sku, list_price, price_text, availability, review_count, stock_status, shipping_price, selected_options, stock_description.

### Do I need to be logged in to ee.co.uk?

No. It only uses pages of ee.co.uk that are reachable without signing in.

### Does it change anything on ee.co.uk, or only read data?

It only reads. It looks things up on ee.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ee.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ee.co.uk/get-product
