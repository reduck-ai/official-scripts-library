# Get Atlas for Men product

Automatically get Atlas for Men product on atlasformen.fr. Read one product of Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories, with partner sellers) from its link or its reference, as Search Atlas for Men products returns them. Returns its name, brand, price in euros, the struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, every picture of the gallery, colours, sizes with their stock, the stock or dispatch line, every delivery option with its time, price and condition, rating, review count, the first reviews the page shows, description, characteristics and category path. shipping_price is 0 when the page says delivery is free for the product, else the price of the first delivery option listed; delivery gives that option with its condition. A sold out product keeps its price and says so in availability. The site has no postcode or country picker, so ships_to is null. A link to a product that is gone fails with cause not_found, and one that leads to another product with cause other_product. Texts are in French.

- Site: atlasformen.fr
- Address: `reduck/atlasformen.fr/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/atlasformen.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/get-product
```

## Input

- `id` (string, optional): The product's reference, for example Q5104 or 731444. Not used when url is given.
- `url` (string, optional): The product's link, as search-products or list_deals returns it. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay without the coupon, in euros. It can change with the size and the colour for a partner seller.
- `sizes` (array, required)
- `badges` (array, required)
- `coupon` (string | null, required): The offer that gives a lower price, with its condition, in the page's words. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Out of 5. Null when no one rated it.
- `seller` (string | null, required)
- `colours` (array, required): The colours the page lets the shopper choose. Empty when it offers no choice.
- `reviews` (array, required): The first reviews, newest first, as the page loads them.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option, with its time, price and condition.
- `discount` (string | null, required)
- `promises` (array, required): The lines under the basket button: delivery, returns, payment.
- `ships_to` (string | null, required): Null: the page names no place for its delivery.
- `condition` (string | null, required): Null: the site states none.
- `attributes` (array, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price beside price. Null when there is none.
- `price_text` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): The page's sold out line, else its dispatch line, else its delivery line.
- `coupon_price` (number | null, required): The price of the product with that offer, as the page shows it.
- `review_count` (integer | null, required)
- `delivery_note` (string | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free for this product, else the price of the first delivery option.
- `delivery_options` (array, required)
- `list_price_label` (string | null, required): What the page writes under the struck-through price, for example Prix conseillé.

## FAQ

### What does "Get Atlas for Men product" do?

Read one product of Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories, with partner sellers) from its link or its reference, as Search Atlas for Men products returns them. Returns its name, brand, price in euros, the struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, every picture of the gallery, colours, sizes with their stock, the stock or dispatch line, every delivery option with its time, price and condition, rating, review count, the first reviews the page shows, description, characteristics and category path. shipping_price is 0 when the page says delivery is free for the product, else the price of the first delivery option listed; delivery gives that option with its condition. A sold out product keeps its price and says so in availability. The site has no postcode or country picker, so ships_to is null. A link to a product that is gone fails with cause not_found, and one that leads to another product with cause other_product. Texts are in French.

### How do I automatically get Atlas for Men product on atlasformen.fr?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/get-product

### Is there a atlasformen.fr API to get Atlas for Men product?

You do not need one. "Get Atlas for Men product" drives the real atlasformen.fr pages in a browser, so it works whether or not atlasformen.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, sizes, badges, coupon, images, rating, seller, colours, reviews, currency, delivery, discount, promises, ships_to, condition, attributes, breadcrumb, list_price, price_text, description, availability, coupon_price, review_count, delivery_note, shipping_price, delivery_options, list_price_label.

### Do I need to be logged in to atlasformen.fr?

No. It only uses pages of atlasformen.fr that are reachable without signing in.

### Does it change anything on atlasformen.fr, or only read data?

It only reads. It looks things up on atlasformen.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/atlasformen.fr/get-product
