# Get a Marktplaats ad

Automatically get a Marktplaats ad on marktplaats.nl. Read one classified ad of marktplaats.nl from its link or its id (m2477374940), as one object: title, full description, price in euros and the kind of price (fixed, bidding from, bid, see description), the price as the page writes it, the current bids, condition and every labelled detail of the ad (Kenmerken), category, photos, the delivery options with their price (pickup point, home delivery), pickup or shipping, reserved flag, date offered, views and favorites, and the seller block: name, type, years on Marktplaats, rating out of 5 and its review count, place. A classified ad has no product reviews: the rating is the seller's. An ad that was removed is refused with a clear error.

- Site: marktplaats.nl
- Address: `reduck/marktplaats.nl/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/marktplaats.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/get-product
```

## Input

- `url` (string, required): The link of the ad (https://www.marktplaats.nl/v/...), or its id such as m2477374940, as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `bids` (array, optional)
- `price` (number | null, optional)
- `since` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (object, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `reserved` (boolean, optional)
- `condition` (string | null, optional)
- `attributes` (array, optional)
- `buy_it_now` (boolean, optional)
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

### What does "Get a Marktplaats ad" do?

Read one classified ad of marktplaats.nl from its link or its id (m2477374940), as one object: title, full description, price in euros and the kind of price (fixed, bidding from, bid, see description), the price as the page writes it, the current bids, condition and every labelled detail of the ad (Kenmerken), category, photos, the delivery options with their price (pickup point, home delivery), pickup or shipping, reserved flag, date offered, views and favorites, and the seller block: name, type, years on Marktplaats, rating out of 5 and its review count, place. A classified ad has no product reviews: the rating is the seller's. An ad that was removed is refused with a clear error.

### How do I automatically get a Marktplaats ad on marktplaats.nl?

Ask an AI agent connected to Reduck to run reduck/marktplaats.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/get-product

### Is there a marktplaats.nl API to get a Marktplaats ad?

You do not need one. "Get a Marktplaats ad" drives the real marktplaats.nl pages in a browser, so it works whether or not marktplaats.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, bids, name, price, since, images, rating, seller, category, currency, delivery, reserved, condition, attributes, buy_it_now, price_text, price_type, view_count, category_id, description, availability, review_count, delivery_type, shipping_price, bidding_enabled, favorited_count, parent_category, shipping_options.

### Do I need to be logged in to marktplaats.nl?

No. It only uses pages of marktplaats.nl that are reachable without signing in.

### Does it change anything on marktplaats.nl, or only read data?

It only reads. It looks things up on marktplaats.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/marktplaats.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/marktplaats.nl/get-product
