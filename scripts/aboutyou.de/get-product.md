# Get About You product

Automatically get About You product on aboutyou.de. Get the details of one About You Germany product, with each colour and size, its price in euros and its stock.

- Site: aboutyou.de
- Address: `reduck/aboutyou.de/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. You get the name, brand, category, description and every variant with its price, old price, stock state, seller and image. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aboutyou.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product
```

## Input

- `product` (string, required): Product id (the number at the end of the product link) or the product link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows before a size is chosen, without the coupon. When sizes differ in price it is the lowest one (price_text then starts with "Ab"); variants gives the price of each size.
- `badges` (array, required): The labels on the pictures and beside the price, for example "DEAL", "SALE", "Fast ausverkauft".
- `coupon` (string | null, required): The coupon the page offers on this product, in its words: the line beside the price, then each coupon with its value, its condition and its shop, for example "Coupon-Ermäßigung. Spare bis zu 10%: -10% nur für Neukunden! Für Deine nächste Bestellung (Frauen)". The shopper activates it on the product before adding it to the basket. Null when the page offers none.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Null: About You shows no rating on its products.
- `category` (string | null, required)
- `currency` (string | null, required): Currency of the prices, as a code (EUR).
- `delivery` (string | null, required): The delivery cost and time as the page writes them, for example "Kostenloser Versand - Ab 2 - 3 Werktage".
- `ships_to` (string | null, required): Null: the page names no place. Delivery is one promise for Germany.
- `sold_out` (boolean | null, required): True when no size can be bought.
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `productId` (string, required)
- `list_price` (number | null, required): The price before the discount: the original price ("Ursprünglich"), else the struck-through one. Null when the page shows none.
- `price_text` (string | null, required): The price as the page writes it, for example "Ab 104,93€".
- `description` (string | null, required)
- `availability` (string | null, required): The page's stock line ("Fast ausverkauft"), else its delivery time ("Ab 2 - 3 Werktage"). Null when the product is sold out. variants gives the stock of each size.
- `review_count` (integer | null, required): Null: About You shows no reviews on its products.
- `shipping_price` (number | null, required): 0 when the page says delivery of this product is free. Null when free delivery depends on the value of the basket ("Kostenloser Versand ab 34,90€").
- `lowest_price_30_days` (number | null, required): The lowest price of the 30 days before the discount, when the page shows it.

## FAQ

### What does "Get About You product" do?

Get one product of the About You Germany store (aboutyou.de) from its product id or its link: name, brand, category, description, price and price before the discount in euros, lowest price of the last 30 days, labels, pictures, stock line, delivery cost and time, and every variant (one colour in one size) with its own price, stock state, seller, barcode and image. About You shows no ratings or reviews, so those fields are null. A product id or link that About You does not know gives an error that tells you to check it.

### How do I automatically get About You product on aboutyou.de?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product

### Is there a aboutyou.de API to get About You product?

You do not need one. "Get About You product" drives the real aboutyou.de pages in a browser, so it works whether or not aboutyou.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, badges, coupon, images, rating, category, currency, delivery, ships_to, sold_out, variants, condition, productId, list_price, price_text, description, availability, review_count, shipping_price, lowest_price_30_days.

### Do I need to be logged in to aboutyou.de?

No. It only uses pages of aboutyou.de that are reachable without signing in.

### Does it change anything on aboutyou.de, or only read data?

It only reads. It looks things up on aboutyou.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aboutyou.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aboutyou.de/get-product
