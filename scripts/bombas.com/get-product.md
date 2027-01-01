# Get Bombas product

Automatically get Bombas product on bombas.com. Get the details of one Bombas product: price, stock, description, images and every color and size.

- Site: bombas.com
- Address: `reduck/bombas.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## About

It works on the Bombas US store, with prices in US dollars. Give it the product's link or its short name in the link. Use it to check a price, a sale or which colors and sizes are in stock. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product
```

## Input

- `product` (string, required): The product handle (womens-classic-marls-ankle) or its bombas.com link. A link keeps its color and size (?variant=white&size=l); without them, the page shows the ones it selects.
- `country` (string, optional): Country to ship to, as a 2-letter code (CA, NL): prices, currency and shipping are then those of that country.

## Output

- `url` (string, required): The product in the color and size selected.
- `name` (string, required)
- `handle` (string, required)
- `variants` (array, required)
- `id` (string | null, optional)
- `care` (string | null, optional)
- `type` (string | null, optional)
- `brand` (string | null, optional)
- `packs` (array, optional): The same product as a single and in packs, each a product of its own.
- `price` (number | null, optional): The price to pay, pack savings taken off. Null when the page shows none, as for a product no longer sold.
- `coupon` (string | null, optional): What to do to pay less than price, as the page writes it, e.g. "Save 10% on 4+ Singles; 20% Off First Order with Code COMFORT20".
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5. Null when no one rated it.
- `options` (array, optional)
- `reviews` (array, optional): The reviews the page shows first.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The shipping line of the page, e.g. "Free Shipping Over $75 + Free Returns".
- `features` (array, optional)
- `in_stock` (boolean | null, optional): Whether the selected color and size can be bought.
- `selected` (object, optional): The color and size that price and in_stock are for.
- `ships_to` (string | null, optional): The country the page ships to.
- `condition` (string | null, optional): Null: the store states none.
- `image_url` (string | null, optional)
- `materials` (string | null, optional)
- `list_price` (number | null, optional): The struck price. Null when the page strikes none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The page gives no stock line: this is its shipping line when the selected color and size can be bought, null when they cannot.
- `review_count` (integer | null, optional): As the page counts it: the reviews of the same sock in its other packs and designs are included.
- `discount_label` (string | null, optional): As the page writes it, e.g. "10% Pack Savings".
- `shipping_price` (number | null, optional): Null: it depends on the order's amount (see shipping_details).
- `shipping_details` (array | null, optional): The lines of the page's shipping panel: each option, its delay and its price. Null when the panel did not open.

## FAQ

### What does "Get Bombas product" do?

Get one product of the Bombas store (bombas.com) by its handle or link: name, price after pack savings and struck price, the offers that lower it (quantity discount, first-order code), stock, rating, review count and first reviews, description, materials, images, shipping line and shipping options, options (color, size), the other packs of the product, and every variant with its variant_id, color, size, price and stock. An optional country gives the prices, currency and shipping of that country. A product the store does not have fails with an error.

### How do I automatically get Bombas product on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product

### Is there a bombas.com API to get Bombas product?

You do not need one. "Get Bombas product" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, care, name, type, brand, packs, price, coupon, handle, images, rating, options, reviews, currency, delivery, features, in_stock, selected, ships_to, variants, condition, image_url, materials, list_price, description, availability, review_count, discount_label, shipping_price, shipping_details.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It only reads. It looks things up on bombas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/get-product
