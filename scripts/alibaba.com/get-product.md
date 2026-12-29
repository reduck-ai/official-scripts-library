# Get Alibaba.com product

Automatically get Alibaba.com product on alibaba.com. Get one Alibaba.com product page: price tiers, minimum order, variants, supplier details and shipping options.

- Site: alibaba.com
- Address: `reduck/alibaba.com/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to evaluate a product and its supplier before you order or ask for a quote. You get the price for each quantity range, the minimum order, every variant with its price and stock, the supplier's details and ratings, and the shipping options to your country. Prices are in the currency Alibaba.com sets for the browser. Products that only take a quote request have no shipping options. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alibaba.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alibaba.com/get-product
```

## Input

- `product_id` (string, required): Alibaba.com product id, as Search Alibaba.com products gives it, or a product page link (www.alibaba.com/product-detail/..._<id>.html).
- `country` (string, optional): The country to deliver to, as a two-letter code (CA, US, NL), as the site's Deliver to picker sets it: prices then come in the currency Alibaba.com uses for that country. Without it, the country Alibaba.com picks for this browser.
- `zipCode` (string, optional): A postcode of the delivery country (country, or the country Alibaba.com picks for this browser), as the site's Deliver to picker takes it, for example 10001 or M5V 3L9.

## Output

- `url` (string, required)
- `name` (string, required)
- `currency` (string | null, required): Three-letter code of the display currency the prices are in, for example EUR.
- `shipping` (object | null, required): Shipping as the page quotes it for the minimum order quantity.
- `supplier` (object, required)
- `variants` (array, required): Every variant, one value of each variant attribute. Empty for a product with no variant.
- `product_id` (string, required)
- `price_tiers` (array, required): Unit price by order quantity, lowest quantity first. Empty when the price depends on the variant only.
- `unit` (string | null, optional): The unit the quantities count, for example piece.
- `price` (number | null, optional): The unit price of the lowest quantity tier, as the page shows it first: its sale price when the product is on sale.
- `coupon` (string | null, optional): The offers of the page's benefits bar for an order that meets a condition, in the page's words, joined with "; ". Shipping offers stay out (see shipping). Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `category` (array, optional)
- `delivery` (string | null, optional): The fee line and the date line of the shipping option the page selects, in the page's words.
- `ships_to` (string | null, optional): The place the header's Deliver to line names, in the page's words, for example "Deliver to: 10001, US": prices, currency and shipping are for this place.
- `condition` (string | null, optional): Alibaba.com shows no condition: always null.
- `price_max` (number | null, optional)
- `sold_text` (string | null, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional): The price the page strikes through beside price, for the same tier. Null when the product is not on sale.
- `price_text` (string | null, optional): The price as the page shows it, for example "€6.47-7.40"; the struck-through range for a product on sale.
- `availability` (string | null, optional): The estimated delivery line of the shipping option the page selects, in the page's words. Null when the page quotes no shipping.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): The shipping fee of the option the page selects, for the minimum order quantity, in the display currency. 0 for free shipping. Null when the page quotes no shipping.
- `can_add_to_cart` (boolean, optional): False for a product that the supplier sells only through a quote request.
- `variant_attributes` (array, optional)
- `minimum_order_quantity` (number | null, optional)

## FAQ

### What does "Get Alibaba.com product" do?

Read one Alibaba.com product page by product id or product link: name, price tiers (quantity range and unit price), price range, display currency, minimum order quantity and unit, whether it can go in the cart, the variant attributes and every variant with its variant id, price and stock, the supplier (name, company id, country, years on Alibaba.com, verified mark, response time, on-time delivery rate, rating, business type, store link), the shipping options to the browser's ship-to country (method, fee, delivery time), images, key attributes, category path, rating, review count and sold text. Prices are in the display currency that Alibaba.com sets for the browser. A product that does not exist or is no longer on sale fails with an error that says so. Products that only take a quote request have no shipping options and can_add_to_cart false.

### How do I automatically get Alibaba.com product on alibaba.com?

Ask an AI agent connected to Reduck to run reduck/alibaba.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alibaba.com/get-product

### Is there a alibaba.com API to get Alibaba.com product?

You do not need one. "Get Alibaba.com product" drives the real alibaba.com pages in a browser, so it works whether or not alibaba.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: country, zipCode.

### What does it return?

It returns url, name, unit, price, coupon, images, rating, category, currency, delivery, shipping, ships_to, supplier, variants, condition, price_max, sold_text, attributes, list_price, price_text, product_id, price_tiers, availability, review_count, shipping_price, can_add_to_cart, variant_attributes, minimum_order_quantity.

### Do I need to be logged in to alibaba.com?

No. It only uses pages of alibaba.com that are reachable without signing in.

### Does it change anything on alibaba.com, or only read data?

It only reads. It looks things up on alibaba.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alibaba.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alibaba.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alibaba.com/get-product
