# Get Ace Hardware product

Automatically get Ace Hardware product on acehardware.com. Read one product of acehardware.com from its item number or its URL: name, brand, item and manufacturer numbers, UPC, price and the struck-through price before a discount with the page's price label (for example Sale) and saving, coupon (what to do to pay less, such as an Ace Rewards offer or Buy More and Save) with the Ace Rewards price, the page's promotions, currency, images, rating and review count, description, features, specifications, options when the product comes in several, and the pickup and shipping options with their stock lines for the store ships_to names. shipping_price is 0 when the page says shipping is free with no condition. zipCode sets the nearest store to a US ZIP code; without it, the site picks one from the browser's location. Returns the URL and item number of the page the browser ends on. An item number that does not exist fails with cause not_found.

- Site: acehardware.com
- Address: `reduck/acehardware.com/get-product`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acehardware.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acehardware.com/get-product
```

## Input

- `id` (string, optional): Ace Hardware item number, the id of Search Ace Hardware products (for example 2020832).
- `url` (string, optional): The product page URL on acehardware.com. Give id or url.
- `zipCode` (string, optional): A US ZIP code: the page is read for the nearest Ace store to it, as the site's store picker sets it. Omit for the store the site picks from the browser's location.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon.
- `coupon` (string | null, required): What to do to pay less than price, and what it saves, in the page's words, for example "$30.00 off Ace Rewards Exclusive" or "Buy More and Save on select Milwaukee PACKOUT. Spend $199, Save $50." Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5; null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The Ship or Delivery tile's lines, for example "Delivery: Get it Tue, Dec 29, FREE Ace Rewards Delivery on qualifying orders of $50+."
- `ships_to` (string | null, required): The store the page is shown for, as the header names it (for example New York - 8th Ave): its prices, stock, pickup and delivery lines are that store's.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The first tile the shopper can get, with its lines, for example "Ships to Store for Pickup: Get it Sat, Dec 19, FREE, 75 available".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says shipping is free with no condition. Null when it shows no cost before checkout, or a free delivery under a condition.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `store` (string | null, optional): The store the page shows pickup for.
- `badges` (array, optional)
- `saving` (string | null, optional): As the page writes it, for example Save 43%.
- `options` (array, optional)
- `features` (array, optional)
- `list_price` (number | null, optional): The struck-through price, null when the page shows none.
- `promotions` (array, optional): The lines of the page's Promotions block, free shipping included.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `fulfillment` (array, optional)
- `price_label` (string | null, optional): The label above the price, for example Sale.
- `member_price` (number | null, optional): The price the page shows for Ace Rewards members, null when it shows none.
- `specifications` (array, optional)
- `mfr_part_number` (string | null, optional)

## FAQ

### What does "Get Ace Hardware product" do?

Read one product of acehardware.com from its item number or its URL: name, brand, item and manufacturer numbers, UPC, price and the struck-through price before a discount with the page's price label (for example Sale) and saving, coupon (what to do to pay less, such as an Ace Rewards offer or Buy More and Save) with the Ace Rewards price, the page's promotions, currency, images, rating and review count, description, features, specifications, options when the product comes in several, and the pickup and shipping options with their stock lines for the store ships_to names. shipping_price is 0 when the page says shipping is free with no condition. zipCode sets the nearest store to a US ZIP code; without it, the site picks one from the browser's location. Returns the URL and item number of the page the browser ends on. An item number that does not exist fails with cause not_found.

### How do I automatically get Ace Hardware product on acehardware.com?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/get-product

### Is there a acehardware.com API to get Ace Hardware product?

You do not need one. "Get Ace Hardware product" drives the real acehardware.com pages in a browser, so it works whether or not acehardware.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, upc, url, name, brand, price, store, badges, coupon, images, rating, saving, options, currency, delivery, features, ships_to, condition, list_price, promotions, breadcrumbs, description, fulfillment, price_label, availability, member_price, review_count, shipping_price, specifications, mfr_part_number.

### Do I need to be logged in to acehardware.com?

No. It only uses pages of acehardware.com that are reachable without signing in.

### Does it change anything on acehardware.com, or only read data?

It only reads. It looks things up on acehardware.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acehardware.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acehardware.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acehardware.com/get-product
