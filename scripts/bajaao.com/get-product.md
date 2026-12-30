# Get Bajaao product

Automatically get Bajaao product on bajaao.com. Read one product page of Bajaao (bajaao.com) from its URL or handle: name as the page writes it (with the selected variant), price and struck-through price in INR with their text, discount label, SKU, brand, selected variant and its options, all variants with their price and stock, gallery pictures, rating and review count, the shipping line the page shows (for example "Same Day Shipping") or "Out of stock", and the reviews shown on the page (author, stars, date, title, text). coupon says when the page offers to negotiate a lower price in its chat; used_offers lists the open-box and used units shown beside the product; perks lists the warranty, cashback and return promises. With zipCode (an Indian PIN code) the script checks it in the page's shipping box and returns the estimated delivery line, for example "Estimated Delivery By: Dec 30"; without it, or for a sold-out product, delivery is null. A link that no longer leads to a product fails with cause not_found.

- Site: bajaao.com
- Address: `reduck/bajaao.com/get-product`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bajaao.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bajaao.com/get-product
```

## Input

- `id` (string, optional): The product handle, as search-products returns it in id. Used when url is not given.
- `url` (string, optional): The product URL (https://www.bajaao.com/products/<handle>), optionally with ?variant=<id>.
- `zipCode` (string, optional): An Indian PIN code (6 digits) to get the estimated delivery date for.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `perks` (array, optional): The store's promises shown under the buy button, such as the warranty, the cashback of its loyalty program and the return policy.
- `coupon` (string | null, optional): What to do to pay less than price: Bajaao's Negotiate button opens a chat that offers a lower price on this product. The page does not say how much it saves. Null when the page shows no such offer.
- `vendor` (string | null, optional)
- `options` (array, optional)
- `variant` (object | null, optional)
- `variants` (array, optional)
- `available` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `used_offers` (array, optional): The open-box or used units of this product that the page offers beside it, each with its price, on a page of its own.
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Bajaao product" do?

Read one product page of Bajaao (bajaao.com) from its URL or handle: name as the page writes it (with the selected variant), price and struck-through price in INR with their text, discount label, SKU, brand, selected variant and its options, all variants with their price and stock, gallery pictures, rating and review count, the shipping line the page shows (for example "Same Day Shipping") or "Out of stock", and the reviews shown on the page (author, stars, date, title, text). coupon says when the page offers to negotiate a lower price in its chat; used_offers lists the open-box and used units shown beside the product; perks lists the warranty, cashback and return promises. With zipCode (an Indian PIN code) the script checks it in the page's shipping box and returns the estimated delivery line, for example "Estimated Delivery By: Dec 30"; without it, or for a sold-out product, delivery is null. A link that no longer leads to a product fails with cause not_found.

### How do I automatically get Bajaao product on bajaao.com?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/get-product

### Is there a bajaao.com API to get Bajaao product?

You do not need one. "Get Bajaao product" drives the real bajaao.com pages in a browser, so it works whether or not bajaao.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, perks, price, coupon, images, rating, vendor, options, reviews, variant, currency, delivery, ships_to, variants, available, condition, list_price, price_text, used_offers, availability, review_count, discount_label, shipping_price, list_price_text.

### Do I need to be logged in to bajaao.com?

No. It only uses pages of bajaao.com that are reachable without signing in.

### Does it change anything on bajaao.com, or only read data?

It only reads. It looks things up on bajaao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bajaao.com/get-product
