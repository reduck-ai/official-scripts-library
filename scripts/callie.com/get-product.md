# Get Callie product

Automatically get Callie product on callie.com. Read one product of Callie (callie.com, personalized gifts, United States) from its link, or the last part of it, as Search Callie products and List Callie deals return it. Returns name, price in US dollars with the choices the page selects first, the struck-through price before a discount and its label, the saving under a condition with its steps (coupon), pictures, the processing time line ("Ship in: 1-3 days"), the first way to deliver with its price and time, all the ways to deliver, badges, rating, review count and the first reviews of the page, the options (color, size, text to engrave) with their values and what each adds to the price, description, specifications and the holiday delivery promise when shown. Every product is made to order: the page shows no stock line. The shop names no delivery place and asks for no postcode, and its country list leads to its stores on other addresses, so ships_to is null. A product that does not exist fails with cause "not_found", and a link that opens another product is refused.

- Site: callie.com
- Address: `reduck/callie.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callie.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callie.com/get-product
```

## Input

- `product` (string, required): The link of the product page on www.callie.com, or its last part, e.g. personalized-elegant-1-8-birthstones-ring-gift-for-her.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `price` (number | null, optional): The price the page shows first, with the options it selects.
- `badges` (array, optional)
- `coupon` (string | null, optional): A saving below price that asks something of the shopper, in the page's words with its steps, several separated by " | ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5. Null when nobody rated it.
- `options` (array | null, optional): What the shopper chooses or writes, in the page's order. Null when the product has none to choose.
- `reviews` (array, optional): The first reviews the page shows.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first way to deliver, with its price and time, for example "Standard Shipping $ 6.00 9-13 Days".
- `ships_to` (string | null, optional): Null: the shop names no delivery place.
- `subtitle` (string | null, optional): The line under the name, for example "✦ Callie Pick Sterling Silver". Null when the page shows none.
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional): The price struck through beside the price. Null when there is none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The processing time line of the page, for example "Ship in: 1-3 days", else its first delivery line.
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): For example "10% off". Null without a discount.
- `shipping_price` (number | null, optional): The price of the first way to deliver.
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `delivery_promise` (string | null, optional): For example "Guaranteed Valentine's Day Delivery". Null when the page shows none.

## FAQ

### What does "Get Callie product" do?

Read one product of Callie (callie.com, personalized gifts, United States) from its link, or the last part of it, as Search Callie products and List Callie deals return it. Returns name, price in US dollars with the choices the page selects first, the struck-through price before a discount and its label, the saving under a condition with its steps (coupon), pictures, the processing time line ("Ship in: 1-3 days"), the first way to deliver with its price and time, all the ways to deliver, badges, rating, review count and the first reviews of the page, the options (color, size, text to engrave) with their values and what each adds to the price, description, specifications and the holiday delivery promise when shown. Every product is made to order: the page shows no stock line. The shop names no delivery place and asks for no postcode, and its country list leads to its stores on other addresses, so ships_to is null. A product that does not exist fails with cause "not_found", and a link that opens another product is refused.

### How do I automatically get Callie product on callie.com?

Ask an AI agent connected to Reduck to run reduck/callie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/get-product

### Is there a callie.com API to get Callie product?

You do not need one. "Get Callie product" drives the real callie.com pages in a browser, so it works whether or not callie.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, price, badges, coupon, images, rating, options, reviews, currency, delivery, ships_to, subtitle, condition, list_price, product_id, description, availability, review_count, discount_label, shipping_price, specifications, delivery_options, delivery_promise.

### Do I need to be logged in to callie.com?

No. It only uses pages of callie.com that are reachable without signing in.

### Does it change anything on callie.com, or only read data?

It only reads. It looks things up on callie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callie.com/get-product
