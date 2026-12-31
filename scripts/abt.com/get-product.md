# Get Abt product

Automatically get Abt product on abt.com. Read one Abt (abt.com) product page by its product id or URL, for a US ZIP code if given. Returns the product id, URL, name, brand, manufacturer model, Abt model, UPC/EAN, color, description, price in US dollars and the price before a deal with its label (for example "Comp. Value"), the savings line as Abt writes it (for example a rebate already in the price and when it ends), the rebates to claim on top of it, the offer badges, the offer of a display or returned unit, the quantity limit, availability and condition, rating and review count with the link to all reviews, the pictures of the gallery, breadcrumb, key features, the spec table, dimensions, the other variants (colors) with their ids and links, the delivery line with its price and place, every delivery and pickup option, the return window and the seller. Reviews themselves are read with Get Abt product reviews. An unknown product id or ZIP code is refused.

- Site: abt.com
- Address: `reduck/abt.com/get-product`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product
```

## Input

- `url` (string, optional): An abt.com product page URL, ending in /p/<id>.html. Used when product_id is not given.
- `zipCode` (string, optional): US ZIP code to deliver to, for example 10001: the price, the delivery and the pickup are then for that place. Without it, Abt picks a place from the browser's address. ships_to says which one.
- `product_id` (string, optional): Abt product id, as in /p/<id>.html (product_id of search-products or list_deals).

## Output

- `url` (string, required): The page's canonical URL.
- `name` (string | null, required): The product's name as the page's heading writes it.
- `price` (number | null, required): The price the page shows, in US dollars, a rebate already in it included (savings_text says so).
- `title` (string | null, required)
- `badges` (array, required): Offer buttons of the price box, for example Rebates Available.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `options` (array, required): The option groups of the price box (for example Screen Size, or Related Products), each value with its price, product and link; selected marks the product of this page.
- `currency` (string | null, required)
- `variants` (array, required): The other color versions the page declares in its product data.
- `attributes` (object, required): The spec table, name to value; units are kept in the value.
- `breadcrumb` (array, required)
- `product_id` (string, required)
- `key_features` (array, required)
- `requested_product_id` (string, required): The product id asked for.
- `gtin` (string | null, optional): UPC/EAN as the page declares it.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional): The manufacturer's model number.
- `coupon` (string | null, optional): The rebates of the page that name an amount, with what to buy, what they save and when they end, joined with " | ". They are not in price. Null when the page shows none.
- `rating` (number | null, optional): Average stars out of 5.
- `seller` (string | null, optional)
- `rebates` (array, optional): Every rebate the page lists, those that only extend the warranty included.
- `delivery` (string | null, optional): The delivery line, for example "Free Shipping Estimated date Jan 4th - Jan 6th".
- `shipping` (string | null, optional): The name of the delivery option, for example Free Shipping.
- `ships_to` (string | null, optional): The city and ZIP code the page delivers to, for example "New York 10001".
- `abt_model` (string | null, optional): Abt's own model number (sku).
- `condition` (string | null, optional): The condition the page shows, for example Pre-Owned. Null when it shows none.
- `image_url` (string | null, optional)
- `dimensions` (object, optional): height, width, depth and weight with their unit, when declared.
- `list_price` (number | null, optional): The price before a deal, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `return_days` (integer | null, optional): The return window the page declares, in days.
- `reviews_url` (string | null, optional): The page with all reviews.
- `availability` (string | null, optional): The stock line of the page (for example Call for availability), else its first delivery or pickup line, else its message on how to order. Null when it shows none.
- `returns_text` (string | null, optional): The returns line of the page, for example an extended holiday return date.
- `review_count` (integer | null, optional)
- `savings_text` (string | null, optional): The savings line under the price as Abt writes it, for example a rebate already in the price and its end date.
- `stock_message` (string | null, optional): Why the product cannot be bought online, in Abt's words, for example that it is sold out or sold in store only.
- `condition_code` (string | null, optional): NewCondition, UsedCondition…
- `shipping_price` (number | null, optional): 0 when the page says delivery is free. Null when it gives no price, or ties it to a condition such as a minimum order.
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional): The site's label for that price, for example Comp. Value.
- `availability_code` (string | null, optional): InStock, OutOfStock, SoldOut, PreOrder, InStoreOnly…
- `display_return_text` (string | null, optional): The offer of a display or returned unit of this product with its own price, for example "Display/Return: $298". It is not the offer of price.
- `fulfillment_options` (array, optional): Every delivery, pickup and installation option the page lists, in its words.
- `quantity_limit_text` (string | null, optional): For example "Limit 2 per customer".

## FAQ

### What does "Get Abt product" do?

Read one Abt (abt.com) product page by its product id or URL, for a US ZIP code if given. Returns the product id, URL, name, brand, manufacturer model, Abt model, UPC/EAN, color, description, price in US dollars and the price before a deal with its label (for example "Comp. Value"), the savings line as Abt writes it (for example a rebate already in the price and when it ends), the rebates to claim on top of it, the offer badges, the offer of a display or returned unit, the quantity limit, availability and condition, rating and review count with the link to all reviews, the pictures of the gallery, breadcrumb, key features, the spec table, dimensions, the other variants (colors) with their ids and links, the delivery line with its price and place, every delivery and pickup option, the return window and the seller. Reviews themselves are read with Get Abt product reviews. An unknown product id or ZIP code is refused.

### How do I automatically get Abt product on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product

### Is there a abt.com API to get Abt product?

You do not need one. "Get Abt product" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns url, gtin, name, brand, color, model, price, title, badges, coupon, images, rating, seller, options, rebates, currency, delivery, shipping, ships_to, variants, abt_model, condition, image_url, attributes, breadcrumb, dimensions, list_price, price_text, product_id, description, return_days, reviews_url, availability, key_features, returns_text, review_count, savings_text, stock_message, condition_code, shipping_price, list_price_text, list_price_label, availability_code, display_return_text, fulfillment_options, quantity_limit_text, requested_product_id.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/get-product
