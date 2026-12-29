# Get Appliances Direct product

Automatically get Appliances Direct product on appliancesdirect.co.uk. Fetch one product of appliancesdirect.co.uk (UK) from its URL: name, brand, sku, price in pounds, saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability (stock and first delivery day), delivery, shipping_price, collection, condition (the grade of a refurbished product), colour or size options with their own URL and price, features, description, specifications, badges, rating with its breakdown, review count and the latest reviews. Without zipCode, delivery is the shop's price for most of the UK. zipCode gives the delivery that the page selects for that UK postcode, with its day and its price, and ships_to is then that postcode; a postcode the shop does not know or deliver to is refused. The page shows the amount saved and no earlier price, so list_price is null. A link whose product is gone, or that opens another product, fails with an error that says so.

- Site: appliancesdirect.co.uk
- Address: `reduck/appliancesdirect.co.uk/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesdirect.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/get-product
```

## Input

- `url` (string, required): The product's page, as Search Appliances Direct products returns it.
- `zipCode` (string, optional): A full UK postcode to deliver to, for example LS1 4AP.

## Output

- `id` (string, required): The site's Quickfind code.
- `sku` (string | null, required)
- `url` (string, required)
- `gtin` (string | null, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay without the coupon, VAT included. Null when the page shows none.
- `badges` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price (enter a code, trade in, claim cashback, buy a pair), what it saves and its condition, in the site's words. price never includes it. Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `pickup` (string | null, required): Where and when the product can be collected.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `saving` (number | null, required): The amount of "You save", in pounds. Null when the page shows none.
- `options` (array, required)
- `reviews` (array | null, required): The 5 latest reviews. Empty when there are none. Null when they could not be read: the review service refuses some browsers.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `features` (array, required)
- `ships_to` (string | null, required): The postcode set by zipCode, else the place of the delivery line, for example "most of the UK".
- `condition` (string | null, required): The grade of a refurbished product. Null for a new one.
- `attributes` (object, required): The specifications of the page. ✓ and ✗ stand for its yes and no marks.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Null: the page shows the amount saved, in saving, and no earlier price. Search Appliances Direct products can give it.
- `price_text` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the page, for example "In Stock - Delivery from Mon 28th Dec" or "Delivery from 6 weeks".
- `review_count` (integer | null, required)
- `energy_rating` (string | null, required)
- `saving_percent` (number | null, required)
- `shipping_price` (number | null, required): What the delivery in delivery adds to price, in pounds. 0 when it is free.
- `delivery_options` (string | null, required): The other delivery prices the page names: next day, and Highlands, Islands and Northern Ireland.
- `rating_breakdown` (object | null, required): The number of reviews for each number of stars.
- `other_condition_from` (number | null, required): The lowest price of the same product in another condition (refurbished for a new one; new or another grade for a refurbished one), when the page shows it.

## FAQ

### What does "Get Appliances Direct product" do?

Fetch one product of appliancesdirect.co.uk (UK) from its URL: name, brand, sku, price in pounds, saving, coupon (the code, trade-in, cashback or pair that takes more off price, with its conditions), images, availability (stock and first delivery day), delivery, shipping_price, collection, condition (the grade of a refurbished product), colour or size options with their own URL and price, features, description, specifications, badges, rating with its breakdown, review count and the latest reviews. Without zipCode, delivery is the shop's price for most of the UK. zipCode gives the delivery that the page selects for that UK postcode, with its day and its price, and ships_to is then that postcode; a postcode the shop does not know or deliver to is refused. The page shows the amount saved and no earlier price, so list_price is null. A link whose product is gone, or that opens another product, fails with an error that says so.

### How do I automatically get Appliances Direct product on appliancesdirect.co.uk?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/get-product

### Is there a appliancesdirect.co.uk API to get Appliances Direct product?

You do not need one. "Get Appliances Direct product" drives the real appliancesdirect.co.uk pages in a browser, so it works whether or not appliancesdirect.co.uk offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, badges, coupon, images, pickup, rating, saving, options, reviews, currency, delivery, features, ships_to, condition, attributes, breadcrumb, list_price, price_text, description, availability, review_count, energy_rating, saving_percent, shipping_price, delivery_options, rating_breakdown, other_condition_from.

### Do I need to be logged in to appliancesdirect.co.uk?

No. It only uses pages of appliancesdirect.co.uk that are reachable without signing in.

### Does it change anything on appliancesdirect.co.uk, or only read data?

It only reads. It looks things up on appliancesdirect.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesdirect.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesdirect.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesdirect.co.uk/get-product
