# Get escarpe.it product

Automatically get escarpe.it product on escarpe.it. Read one product of escarpe.it, the Italian shoe and fashion shop, from its link (the url of Search escarpe.it products): code, brand, name, model, colour, material, category, price in euros, the regular price and the lowest price of the last 30 days that the page strikes through with their discounts, pictures, badges, the promotion banner, every size with whether it can be bought, the delivery line ("Da te: Mar., 22.12 - Gio., 24.12") and the delivery cost line ("Consegna da 0 €"), the rating and review count, and the reviews the page loads. The delivery cost is a starting price, so shipping_price is null. A link that opens no product fails with an error.

- Site: escarpe.it
- Address: `reduck/escarpe.it/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/escarpe.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/escarpe.it/get-product
```

## Input

- `url` (string, required): The product's link on escarpe.it (https://escarpe.it/p/...), or its path (/p/...).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): The name under the brand, as the page writes it.
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, to one decimal as the page shows it. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (null, required): Null: the page names no delivery place. The shop delivers in Italy.
- `condition` (null, required): Null: the shop sells new items and states no condition.
- `availability` (string | null, required): The delivery line of the page; null when the page shows none (a product out of stock).
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page gives delivery only as a starting price ("Consegna da 0 €"), in delivery_cost.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `material` (string | null, optional)
- `full_name` (string | null, optional)
- `promotion` (string | null, optional): The promotion banner of the page, with its condition, for example an extra discount code.
- `price_text` (string | null, optional)
- `out_of_stock` (boolean, optional)
- `delivery_cost` (string | null, optional)
- `regular_price` (number | null, optional)
- `return_policy` (string | null, optional)
- `regular_discount` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)
- `lowest_price_discount` (string | null, optional)

## FAQ

### What does "Get escarpe.it product" do?

Read one product of escarpe.it, the Italian shoe and fashion shop, from its link (the url of Search escarpe.it products): code, brand, name, model, colour, material, category, price in euros, the regular price and the lowest price of the last 30 days that the page strikes through with their discounts, pictures, badges, the promotion banner, every size with whether it can be bought, the delivery line ("Da te: Mar., 22.12 - Gio., 24.12") and the delivery cost line ("Consegna da 0 €"), the rating and review count, and the reviews the page loads. The delivery cost is a starting price, so shipping_price is null. A link that opens no product fails with an error.

### How do I automatically get escarpe.it product on escarpe.it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/get-product

### Is there a escarpe.it API to get escarpe.it product?

You do not need one. "Get escarpe.it product" drives the real escarpe.it pages in a browser, so it works whether or not escarpe.it offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, color, model, price, sizes, badges, images, rating, reviews, category, currency, delivery, material, ships_to, condition, full_name, promotion, price_text, availability, out_of_stock, review_count, delivery_cost, regular_price, return_policy, shipping_price, regular_discount, lowest_price_30_days, lowest_price_discount.

### Do I need to be logged in to escarpe.it?

No. It only uses pages of escarpe.it that are reachable without signing in.

### Does it change anything on escarpe.it, or only read data?

It only reads. It looks things up on escarpe.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/escarpe.it/get-product
