# Get a BYD Australia vehicle

Automatically get a BYD Australia vehicle on bydautomotive.com.au. Read one new BYD car, SUV or ute from its Build & Price page on bydautomotive.com.au, from its link as search-products and list_deals return it (a model page such as /shark-6 works too). price is the Drive Away Price the page shows: vehicle, default options and on-road fees (stamp duty, registration, CTP, dealer delivery fee) for private registration in the state of ships_to. vehicle_price is the price before these fees, and on_road_fees lists each one. zipCode, an Australian postcode, sets the state and the nearest store, and says whether a matching vehicle is in stock there (availability, stock_matches): without it the page prices for its default state and shows no stock line. coupon is the running offer with its dates, such as a cashback paid after delivery: price does not include it. Also returns the pictures, the features, the colours, wheels and interiors with their extra cost, the accessories and the other variants of the model. Vehicles are built to order and collected at a store. The site shows no rating, reviews, condition or struck-out price: these fields are null. A link to no BYD model or variant fails with the cause not_found, an unknown postcode with bad_postcode.

- Site: bydautomotive.com.au
- Address: `reduck/bydautomotive.com.au/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bydautomotive.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/get-product
```

## Input

- `url` (string, required): The link of the vehicle, as search-products or list_deals return it: https://bydautomotive.com.au/configurator/byd-shark-6?spec=1031. The part after spec= is the variant, then any option ids to select. Without it, the variant the page selects first.
- `zipCode` (string, optional): An Australian postcode, such as 3000: it sets the state of the on-road fees and the nearest store.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The Drive Away Price the page shows, on-road fees included, for the place of ships_to.
- `coupon` (string | null, required): The running offer in the site's words, with its dates, such as a cashback. price does not include it.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The state, and the postcode when one was given.
- `condition` (string | null, required)
- `list_price` (number | null, required): Null: the page strikes out no price.
- `availability` (string | null, required): The page's line on vehicles in stock for the postcode. Null without a postcode.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0: the Drive Away Price includes delivery to the state.
- `model` (string | null, optional)
- `options` (array, optional): The colours, wheels, interiors and trays this variant offers.
- `features` (array, optional)
- `page_url` (string, optional): The site opens its Build & Price pages on the site of BYD's official retailer.
- `variants` (array, optional)
- `price_text` (string | null, optional)
- `accessories` (array, optional)
- `order_lines` (array, optional)
- `on_road_fees` (array, optional)
- `pickup_store` (object | null, optional)
- `stock_matches` (array, optional)
- `vehicle_price` (number | null, optional)

## FAQ

### What does "Get a BYD Australia vehicle" do?

Read one new BYD car, SUV or ute from its Build & Price page on bydautomotive.com.au, from its link as search-products and list_deals return it (a model page such as /shark-6 works too). price is the Drive Away Price the page shows: vehicle, default options and on-road fees (stamp duty, registration, CTP, dealer delivery fee) for private registration in the state of ships_to. vehicle_price is the price before these fees, and on_road_fees lists each one. zipCode, an Australian postcode, sets the state and the nearest store, and says whether a matching vehicle is in stock there (availability, stock_matches): without it the page prices for its default state and shows no stock line. coupon is the running offer with its dates, such as a cashback paid after delivery: price does not include it. Also returns the pictures, the features, the colours, wheels and interiors with their extra cost, the accessories and the other variants of the model. Vehicles are built to order and collected at a store. The site shows no rating, reviews, condition or struck-out price: these fields are null. A link to no BYD model or variant fails with the cause not_found, an unknown postcode with bad_postcode.

### How do I automatically get a BYD Australia vehicle on bydautomotive.com.au?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/get-product

### Is there a bydautomotive.com.au API to get a BYD Australia vehicle?

You do not need one. "Get a BYD Australia vehicle" drives the real bydautomotive.com.au pages in a browser, so it works whether or not bydautomotive.com.au offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, model, price, coupon, images, rating, options, currency, delivery, features, page_url, ships_to, variants, condition, list_price, price_text, accessories, order_lines, availability, on_road_fees, pickup_store, review_count, stock_matches, vehicle_price, shipping_price.

### Do I need to be logged in to bydautomotive.com.au?

No. It only uses pages of bydautomotive.com.au that are reachable without signing in.

### Does it change anything on bydautomotive.com.au, or only read data?

It only reads. It looks things up on bydautomotive.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bydautomotive.com.au/get-product
