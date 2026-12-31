# Get a Cash Converters UK product

Automatically get a Cash Converters UK product on cashconverters.co.uk. Read one second-hand item of Cash Converters UK from its URL or its item number: name, item_type, price, list_price (the "was" price), currency (GBP), images (its gallery), availability (the first delivery option the page lists), condition (the page's words, such as "Functions, light cosmetic wear") and condition_grade (1-5 dots), shipping_price and delivery (the first postage option, such as "Regular Postage: 3 – 8 days – £3.99"), delivery_options (every option the page lists, store pickup included), store, store_address and store_phone (the store that holds the item), details (the page's "Product details" pairs: item number, brand, model, colour…), description and breadcrumbs. Each item is a single used item, so rating and review_count are null. Postage is one UK-wide price per item: the site has no postcode or country picker. An item that is sold or removed fails with an error that says so.

- Site: cashconverters.co.uk
- Address: `reduck/cashconverters.co.uk/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/get-product
```

## Input

- `id` (string, optional): The item number (the last part of the URL, e.g. 021000148423), as search-products gives it. Give url or id.
- `url` (string, optional): The product's page, e.g. https://www.cashconverters.co.uk/shop/phones-cameras--computers/phones/smartphones/apple-iphone/021000148423. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `store` (string | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `details` (object, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `item_type` (string | null, optional): The line under the name, e.g. Apple iPhone.
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `store_phone` (string | null, optional)
- `availability` (string | null, optional): The first delivery option the page lists.
- `review_count` (integer | null, optional)
- `store_address` (string | null, optional)
- `shipping_price` (number | null, optional)
- `condition_grade` (integer | null, optional): The filled dots of the condition, 1 to 5. Null when the page draws none.
- `delivery_options` (array, optional)

## FAQ

### What does "Get a Cash Converters UK product" do?

Read one second-hand item of Cash Converters UK from its URL or its item number: name, item_type, price, list_price (the "was" price), currency (GBP), images (its gallery), availability (the first delivery option the page lists), condition (the page's words, such as "Functions, light cosmetic wear") and condition_grade (1-5 dots), shipping_price and delivery (the first postage option, such as "Regular Postage: 3 – 8 days – £3.99"), delivery_options (every option the page lists, store pickup included), store, store_address and store_phone (the store that holds the item), details (the page's "Product details" pairs: item number, brand, model, colour…), description and breadcrumbs. Each item is a single used item, so rating and review_count are null. Postage is one UK-wide price per item: the site has no postcode or country picker. An item that is sold or removed fails with an error that says so.

### How do I automatically get a Cash Converters UK product on cashconverters.co.uk?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/get-product

### Is there a cashconverters.co.uk API to get a Cash Converters UK product?

You do not need one. "Get a Cash Converters UK product" drives the real cashconverters.co.uk pages in a browser, so it works whether or not cashconverters.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, store, coupon, images, rating, details, currency, delivery, ships_to, condition, item_type, list_price, breadcrumbs, description, store_phone, availability, review_count, store_address, shipping_price, condition_grade, delivery_options.

### Do I need to be logged in to cashconverters.co.uk?

No. It only uses pages of cashconverters.co.uk that are reachable without signing in.

### Does it change anything on cashconverters.co.uk, or only read data?

It only reads. It looks things up on cashconverters.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.co.uk/get-product
