# Get Costco UK product

Automatically get Costco UK product on costco.co.uk. Fetch one Costco UK (costco.co.uk) product from its product id (the end of a costco.co.uk/.../p/... link, e.g. 690160) or the link itself: name, brand, price in pounds ("Your Price" after a saving; price_is_from is true when the page says "Starting at"), list_price (the Online Price before the saving) with the saving and its dates, coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, availability, delivery message with its delay, whether shipping is included, rating, review count, the pictures of the gallery, features, description, specifications, breadcrumb, the options of the page (colour, size) with the product id, stock and price of each, the paid services offered with it (disposal, installation) and the purchase limit. A product whose page says "Login For Price" has a null price and members_only true. zipCode sets the delivery postcode, which the site uses for groceries and business delivery only: ships_to names it on those products. Costco shows no item condition, so condition is always null. An id that does not exist fails with cause "not_found". When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.co.uk
- Address: `reduck/costco.co.uk/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/get-product
```

## Input

- `product` (string, required): The product id (the end of a costco.co.uk/.../p/... link, e.g. 690160) or the product page link itself.
- `zipCode` (string, optional): A full UK postcode to deliver to (e.g. M1 1AE), set as the site's Set Delivery Postcode form does.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, after the saving of promo and before the reduction of coupon. Null when the page asks to log in for the price.
- `coupon` (string | null, required): A reduction that is not in price, in the page's words, for example "A further £130 reduction automatically applied at checkout". Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery message of the page, for example "Your estimated delivery time will be 2 business days (excluding weekends and bank holidays) from the time of order. …".
- `ships_to` (string | null, required): The Delivery Postcode that the page names, on the products delivered by area (groceries, business delivery). Null on the others, which have one delivery promise for the country, and when no postcode is set.
- `condition` (string | null, required): Null: Costco's pages state no condition.
- `list_price` (number | null, required): The Online Price that the page shows above the saving. Null without a saving.
- `product_id` (string, required)
- `availability` (string | null, required): "Out of Stock", else the delivery message of the page. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says Shipping Included. Null when it shows no delivery price.
- `ean` (string | null, optional)
- `unit` (string | null, optional): The unit of unit_price, for example "per kg".
- `brand` (string | null, optional)
- `promo` (string | null, optional): The saving, already in price, for example "After £480.00 OFF".
- `options` (array, optional): The choices of the page, such as each colour or size. Empty when the product has none.
- `features` (array, optional)
- `services` (array, optional): The services sold with the product, such as disposal of the old appliance. Empty when there are none.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `promo_ends` (string | null, optional): Last day of the saving (YYYY-MM-DD).
- `unit_price` (number | null, optional)
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional): The most a shopper can buy. Null without a limit.
- `members_only` (boolean, optional): The site shows the price to signed-in members only.
- `promo_starts` (string | null, optional): First day of the saving (YYYY-MM-DD).
- `delivery_name` (string | null, optional): The delivery service the page names above the product, for example "Grocery Delivery".
- `energy_rating` (string | null, optional)
- `price_is_from` (boolean | null, optional): True when the page says "Starting at": the price depends on the options.
- `specifications` (array, optional)
- `stock_quantity` (integer | null, optional): The stock count in the page's data, which the page does not draw. Null when it gives none.
- `delivery_details` (string | null, optional): The text of the page's delivery section.
- `business_delivery` (boolean, optional): Sold for business delivery, to business members.
- `shipping_included` (boolean, optional)

## FAQ

### What does "Get Costco UK product" do?

Fetch one Costco UK (costco.co.uk) product from its product id (the end of a costco.co.uk/.../p/... link, e.g. 690160) or the link itself: name, brand, price in pounds ("Your Price" after a saving; price_is_from is true when the page says "Starting at"), list_price (the Online Price before the saving) with the saving and its dates, coupon (a further reduction that is not in price, for example "A further £130 reduction automatically applied at checkout"), unit price, availability, delivery message with its delay, whether shipping is included, rating, review count, the pictures of the gallery, features, description, specifications, breadcrumb, the options of the page (colour, size) with the product id, stock and price of each, the paid services offered with it (disposal, installation) and the purchase limit. A product whose page says "Login For Price" has a null price and members_only true. zipCode sets the delivery postcode, which the site uses for groceries and business delivery only: ships_to names it on those products. Costco shows no item condition, so condition is always null. An id that does not exist fails with cause "not_found". When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically get Costco UK product on costco.co.uk?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/get-product

### Is there a costco.co.uk API to get Costco UK product?

You do not need one. "Get Costco UK product" drives the real costco.co.uk pages in a browser, so it works whether or not costco.co.uk offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns ean, url, name, unit, brand, price, promo, coupon, images, rating, options, currency, delivery, features, services, ships_to, condition, breadcrumb, list_price, price_text, product_id, promo_ends, unit_price, description, availability, max_quantity, members_only, promo_starts, review_count, delivery_name, energy_rating, price_is_from, shipping_price, specifications, stock_quantity, delivery_details, business_delivery, shipping_included.

### Do I need to be logged in to costco.co.uk?

No. It only uses pages of costco.co.uk that are reachable without signing in.

### Does it change anything on costco.co.uk, or only read data?

It only reads. It looks things up on costco.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.co.uk/get-product
