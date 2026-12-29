# Get About You Czechia product

Automatically get About You Czechia product on aboutyou.cz. Get one product of the About You Czech store (aboutyou.cz) from its product id or its link: name, brand, category, description, price and price before the discount in Czech koruna, last lowest price, the coupon that lowers the price with its conditions, labels, pictures, stock line, delivery cost and time, and every variant (one colour in one size) with its own price, stock state, seller, barcode and image. price is the price without the coupon. A sold-out product has no price. About You shows no ratings or reviews, so those fields are null. A product id or link that About You does not know gives an error that tells you to check it.

- Site: aboutyou.cz
- Address: `reduck/aboutyou.cz/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aboutyou.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/get-product
```

## Input

- `product` (string, required): Product id (the number at the end of the product link) or the product link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows before a size is chosen, without the coupon. When sizes differ in price it is the lowest one (price_text then starts with "Od"); variants gives the price of each size. Null when the product is sold out, as its page shows no price.
- `badges` (array, required): The labels on the pictures and beside the price, for example "DEAL" or "Unisex".
- `coupon` (string | null, required): The coupon that lowers the price once the shopper activates it on the product page: what it saves and its conditions, in the page's words, for example "-10% OSOBNÍ KUPÓN - pouze pro nové zákazníky! ...". Several are separated by " | ". Null when the page shows none.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Null: About You shows no rating on its products.
- `category` (string | null, required)
- `currency` (string | null, required): Currency of the prices, as a code (CZK). Null when there is no price.
- `delivery` (string | null, required): The delivery cost and time as the page writes them, for example "Doprava zdarma - 2 - 3 pracovních dnů".
- `ships_to` (string | null, required): Null: the page names no place. Delivery is one promise for Czechia.
- `sold_out` (boolean | null, required): True when no size can be bought.
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `productId` (string, required)
- `list_price` (number | null, required): The price before the discount: the original price ("Původně"), else the struck-through one. Null when the page shows none.
- `price_text` (string | null, required): The price as the page writes it, for example "Od 396 Kč".
- `description` (string | null, required)
- `availability` (string | null, required): The page's stock line ("Zbývají poslední 3 kusy", "Vyprodáno"), else its delivery time ("2 - 3 pracovních dnů"). variants gives the stock of each size.
- `review_count` (integer | null, required): Null: About You shows no reviews on its products.
- `shipping_price` (number | null, required): 0 when the page says delivery of this product is free. Null when free delivery depends on the value of the basket ("zdarma pro objednávky nad 499 Kč").
- `lowest_price_30_days` (number | null, required): The last lowest price ("Poslední nejnižší cena"), when the page shows it.

## FAQ

### What does "Get About You Czechia product" do?

Get one product of the About You Czech store (aboutyou.cz) from its product id or its link: name, brand, category, description, price and price before the discount in Czech koruna, last lowest price, the coupon that lowers the price with its conditions, labels, pictures, stock line, delivery cost and time, and every variant (one colour in one size) with its own price, stock state, seller, barcode and image. price is the price without the coupon. A sold-out product has no price. About You shows no ratings or reviews, so those fields are null. A product id or link that About You does not know gives an error that tells you to check it.

### How do I automatically get About You Czechia product on aboutyou.cz?

Ask an AI agent connected to Reduck to run reduck/aboutyou.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/get-product

### Is there a aboutyou.cz API to get About You Czechia product?

You do not need one. "Get About You Czechia product" drives the real aboutyou.cz pages in a browser, so it works whether or not aboutyou.cz offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, badges, coupon, images, rating, category, currency, delivery, ships_to, sold_out, variants, condition, productId, list_price, price_text, description, availability, review_count, shipping_price, lowest_price_30_days.

### Do I need to be logged in to aboutyou.cz?

No. It only uses pages of aboutyou.cz that are reachable without signing in.

### Does it change anything on aboutyou.cz, or only read data?

It only reads. It looks things up on aboutyou.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aboutyou.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aboutyou.cz/get-product
