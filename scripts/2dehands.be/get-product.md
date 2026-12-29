# Get a 2dehands ad

Automatically get a 2dehands ad on 2dehands.be. Read one classified ad of 2dehands.be from its link or its id (m2479171161), as one object: title, full description, price in euros and the kind of price (fixed, bidding from, bid, see description, free), the price as the page writes it, the discount code the seller gives in the text and what it saves (coupon), the current bids, condition and every labelled detail of the ad, category, photos, the delivery line with its price, the shipping options, pickup or shipping, reserved flag, date offered, views and favorites, and the seller: name, type, years on 2dehands, place, rating out of 5 and its review count. A classified ad has no product reviews: the rating is the seller's. An ad with no asking price has a null price; a free ad has price 0. An ad that was removed is refused with a clear error.

- Site: 2dehands.be
- Address: `reduck/2dehands.be/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/2dehands.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/2dehands.be/get-product
```

## Input

- `url` (string, required): The link of the ad (https://www.2dehands.be/v/...), or its id such as m2479171161, as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `bids` (array, optional)
- `price` (number | null, optional)
- `since` (string | null, optional)
- `coupon` (string | null, optional): The discount code the seller gives in the text of the ad and what it saves, in the seller's words. Null when the text gives none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (object, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): Null when the ad is pickup only.
- `reserved` (boolean, optional)
- `ships_to` (null, optional): Always null: the ad page names no place for its delivery prices.
- `condition` (string | null, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional): Always null: 2dehands strikes no earlier price beside the price of an ad.
- `price_text` (string | null, optional)
- `price_type` (string | null, optional)
- `view_count` (integer | null, optional)
- `category_id` (integer | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_type` (string | null, optional)
- `shipping_price` (number | null, optional)
- `bidding_enabled` (boolean, optional)
- `favorited_count` (integer | null, optional)
- `parent_category` (string | null, optional)
- `shipping_options` (array, optional)

## FAQ

### What does "Get a 2dehands ad" do?

Read one classified ad of 2dehands.be from its link or its id (m2479171161), as one object: title, full description, price in euros and the kind of price (fixed, bidding from, bid, see description, free), the price as the page writes it, the discount code the seller gives in the text and what it saves (coupon), the current bids, condition and every labelled detail of the ad, category, photos, the delivery line with its price, the shipping options, pickup or shipping, reserved flag, date offered, views and favorites, and the seller: name, type, years on 2dehands, place, rating out of 5 and its review count. A classified ad has no product reviews: the rating is the seller's. An ad with no asking price has a null price; a free ad has price 0. An ad that was removed is refused with a clear error.

### How do I automatically get a 2dehands ad on 2dehands.be?

Ask an AI agent connected to Reduck to run reduck/2dehands.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/2dehands.be/get-product

### Is there a 2dehands.be API to get a 2dehands ad?

You do not need one. "Get a 2dehands ad" drives the real 2dehands.be pages in a browser, so it works whether or not 2dehands.be offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, bids, name, price, since, coupon, images, rating, seller, category, currency, delivery, reserved, ships_to, condition, attributes, list_price, price_text, price_type, view_count, category_id, description, availability, review_count, delivery_type, shipping_price, bidding_enabled, favorited_count, parent_category, shipping_options.

### Do I need to be logged in to 2dehands.be?

No. It only uses pages of 2dehands.be that are reachable without signing in.

### Does it change anything on 2dehands.be, or only read data?

It only reads. It looks things up on 2dehands.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/2dehands.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/2dehands.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/2dehands.be/get-product
