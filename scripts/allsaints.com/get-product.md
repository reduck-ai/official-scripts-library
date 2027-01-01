# Get AllSaints product

Automatically get AllSaints product on allsaints.com. Read one product of AllSaints (allsaints.com) from its URL or its id (for example W086LB-5: the id is one colour of the product), as Search AllSaints products and List AllSaints deals return them. Returns its name, price, the first struck-through price (list_price) and all of them, badges, promotions, delivery line and price, pictures, description, details, fabric and care, country of origin, fit, model note, breadcrumb, the colours and the sizes with whether each can be bought and its stock note ("Only 2 left"), and the delivery and returns text. price already holds a promotion that applies to a reduced product. Prices are in pounds for the United Kingdom by default; country sets another country of the shop's country picker, with its own store, range and currency, and ships_to is the place the page then names. availability is the stock line when the page shows one, else the delivery line. The shop shows no rating, review or condition, so these fields are null. A product that the shop does not sell, or not in that country, is refused with the cause not_found.

- Site: allsaints.com
- Address: `reduck/allsaints.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allsaints.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allsaints.com/get-product
```

## Input

- `url` (string, required): The product's URL on allsaints.com, or its id, for example W086LB-5.
- `country` (string, optional): A country code (NL) for delivery to another country, from the shop's country picker. Default: the store of the URL, else the United Kingdom store.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, with the promotion that the shop already applies to it.
- `coupon` (string | null, required): A promotion the shopper must still act on to pay less than price, in the page's words. Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery dates, then the delivery price line, in the page's words.
- `ships_to` (string | null, required): The country, language and currency the page names, for example "United Kingdom | EN (£)".
- `condition` (string | null, required): Null: the shop states no condition.
- `list_price` (number | null, required): The first price the page strikes through (Was). Null when it strikes none.
- `availability` (string | null, required): The stock line when the page shows one, else the delivery line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says standard delivery is free on all orders. Null when it gives no delivery price, or one with a condition.
- `fit` (string | null, optional)
- `color` (string | null, optional)
- `badges` (array, optional)
- `details` (array, optional)
- `made_in` (string | null, optional)
- `options` (array, optional): Each choice of the page (colour, size) with its values.
- `breadcrumb` (array, optional)
- `model_note` (string | null, optional): For example Model wears size 8 and is 5'9.
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `fabric_and_care` (array, optional)
- `previous_prices` (array, optional): Every price the page strikes through, in order (Was, Then was).
- `delivery_and_returns` (string | null, optional): The page's text on delivery options, their prices, and returns.

## FAQ

### What does "Get AllSaints product" do?

Read one product of AllSaints (allsaints.com) from its URL or its id (for example W086LB-5: the id is one colour of the product), as Search AllSaints products and List AllSaints deals return them. Returns its name, price, the first struck-through price (list_price) and all of them, badges, promotions, delivery line and price, pictures, description, details, fabric and care, country of origin, fit, model note, breadcrumb, the colours and the sizes with whether each can be bought and its stock note ("Only 2 left"), and the delivery and returns text. price already holds a promotion that applies to a reduced product. Prices are in pounds for the United Kingdom by default; country sets another country of the shop's country picker, with its own store, range and currency, and ships_to is the place the page then names. availability is the stock line when the page shows one, else the delivery line. The shop shows no rating, review or condition, so these fields are null. A product that the shop does not sell, or not in that country, is refused with the cause not_found.

### How do I automatically get AllSaints product on allsaints.com?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/get-product

### Is there a allsaints.com API to get AllSaints product?

You do not need one. "Get AllSaints product" drives the real allsaints.com pages in a browser, so it works whether or not allsaints.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, fit, url, name, color, price, badges, coupon, images, rating, details, made_in, options, currency, delivery, ships_to, condition, breadcrumb, list_price, model_note, price_text, promotions, description, availability, review_count, shipping_price, fabric_and_care, previous_prices, delivery_and_returns.

### Do I need to be logged in to allsaints.com?

No. It only uses pages of allsaints.com that are reachable without signing in.

### Does it change anything on allsaints.com, or only read data?

It only reads. It looks things up on allsaints.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allsaints.com/get-product
