# Get JYSK Romania product

Automatically get JYSK Romania product on jysk.ro. Read one jysk.ro product from its URL or its id (as Search JYSK Romania products returns them): name, price and price before the discount in lei, discount, offer dates, pictures, the stock lines of its delivery and Click and Collect options, rating and review count, the reviews its page holds, its variants (for example sizes) with their prices, brand, description and categories. Pass zipCode (a Romanian postcode, six digits) to read the Click and Collect line of the JYSK store nearest to it, which ships_to names; without it, ships_to is null. The price and home delivery are the same in the whole country. Fails with a not_found error when the product does not exist, or when the site's store picker does not know the postcode.

- Site: jysk.ro
- Address: `reduck/jysk.ro/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jysk.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jysk.ro/get-product
```

## Input

- `id` (string, optional): The product's id (its article number), for example 4260804. Give url or id.
- `url` (string, optional): The product's URL on jysk.ro, for example https://jysk.ro/dormitor/perne/perne-cu-umplutura-din-fibre/perna-fibre-50x70-ulvik.
- `zipCode` (string, optional): A Romanian postcode, six digits (for example 400001). The Click and Collect lines are then those of the JYSK store nearest to it, as the site's store picker finds it. The price and home delivery are the same in the whole country.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line beyond its stock line.
- `ships_to` (string | null, required): The JYSK store the page names once zipCode chose it (JYSK Cluj Mărăști). Null without zipCode: the page names no place, and delivery is one promise for Romania.
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line of the delivery option (Livrare), else of Click and Collect, in the page's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price before checkout.
- `brand` (string | null, optional)
- `labels` (array, optional)
- `series` (string | null, optional)
- `reviews` (array, optional)
- `variants` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `store_stock` (string | null, optional): The Click and Collect line: that of the chosen store with zipCode, else the number of stores that have it.
- `offer_ends_at` (string | null, optional)
- `variant_label` (string | null, optional)
- `delivery_stock` (string | null, optional)
- `list_price_text` (string | null, optional)
- `offer_starts_at` (string | null, optional)
- `discount_percent` (number | null, optional)
- `click_and_collect` (string | null, optional)
- `stores_with_stock` (integer | null, optional)

## FAQ

### What does "Get JYSK Romania product" do?

Read one jysk.ro product from its URL or its id (as Search JYSK Romania products returns them): name, price and price before the discount in lei, discount, offer dates, pictures, the stock lines of its delivery and Click and Collect options, rating and review count, the reviews its page holds, its variants (for example sizes) with their prices, brand, description and categories. Pass zipCode (a Romanian postcode, six digits) to read the Click and Collect line of the JYSK store nearest to it, which ships_to names; without it, ships_to is null. The price and home delivery are the same in the whole country. Fails with a not_found error when the product does not exist, or when the site's store picker does not know the postcode.

### How do I automatically get JYSK Romania product on jysk.ro?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/get-product

### Is there a jysk.ro API to get JYSK Romania product?

You do not need one. "Get JYSK Romania product" drives the real jysk.ro pages in a browser, so it works whether or not jysk.ro offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, images, labels, rating, series, reviews, currency, delivery, ships_to, variants, condition, categories, list_price, price_text, description, store_stock, availability, review_count, offer_ends_at, variant_label, delivery_stock, shipping_price, list_price_text, offer_starts_at, discount_percent, click_and_collect, stores_with_stock.

### Do I need to be logged in to jysk.ro?

No. It only uses pages of jysk.ro that are reachable without signing in.

### Does it change anything on jysk.ro, or only read data?

It only reads. It looks things up on jysk.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jysk.ro/get-product
