# Get a Cash Converters Australia product

Automatically get a Cash Converters Australia product on cashconverters.com.au. Read one second-hand item of Cash Converters Australia (cashconverters.com.au) from its URL or its item number, as Search Cash Converters Australia products returns them: name, item_type, price, list_price (the "was" price), currency (AUD), images (its gallery), availability (the first delivery option the page lists, or "Sold"), condition (the page's words, such as "In good condition, little sign of wear") and condition_grade (1-5 dots), both null when the item is not graded, shipping_price and delivery (the first postage option, such as "Regular Postage: 4 – 10 days – $9.75"), delivery_options (every line the page lists, express postage and store pickup included), warranty, store, store_address, store_phone and store_hours (the store that holds the item), details (the page's "Product details" pairs: item number, brand, model, colour…), description and breadcrumbs. Each item is a single used item, so rating and review_count are null. An item sold recently keeps its page: availability is then "Sold", with its last price and no delivery. Its item number alone no longer finds it, only its URL. An item whose page is gone fails with cause not_found. Postage is one Australia-wide price per item: the site has no postcode or country picker.

- Site: cashconverters.com.au
- Address: `reduck/cashconverters.com.au/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/get-product
```

## Input

- `id` (string, optional): The item number (the last part of the URL, e.g. 040800457028), as search-products gives it. Give url or id.
- `url` (string, optional): The product's page, e.g. https://www.cashconverters.com.au/shop/tools-motor-hardware/power-tools-industrial/drills/drill/040800457028. Give url or id.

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
- `warranty` (string | null, optional)
- `condition` (string | null, optional)
- `item_type` (string | null, optional): The line under the name, e.g. Apple iPhone.
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `store_hours` (string | null, optional)
- `store_phone` (string | null, optional)
- `availability` (string | null, optional): The first delivery option the page lists, or "Sold".
- `review_count` (integer | null, optional)
- `store_address` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the postage is free. Null when the store quotes it on request, or for pickup only.
- `condition_grade` (integer | null, optional): The filled dots of the condition, 1 to 5. Null when the page draws none.
- `delivery_options` (array, optional)

## FAQ

### What does "Get a Cash Converters Australia product" do?

Read one second-hand item of Cash Converters Australia (cashconverters.com.au) from its URL or its item number, as Search Cash Converters Australia products returns them: name, item_type, price, list_price (the "was" price), currency (AUD), images (its gallery), availability (the first delivery option the page lists, or "Sold"), condition (the page's words, such as "In good condition, little sign of wear") and condition_grade (1-5 dots), both null when the item is not graded, shipping_price and delivery (the first postage option, such as "Regular Postage: 4 – 10 days – $9.75"), delivery_options (every line the page lists, express postage and store pickup included), warranty, store, store_address, store_phone and store_hours (the store that holds the item), details (the page's "Product details" pairs: item number, brand, model, colour…), description and breadcrumbs. Each item is a single used item, so rating and review_count are null. An item sold recently keeps its page: availability is then "Sold", with its last price and no delivery. Its item number alone no longer finds it, only its URL. An item whose page is gone fails with cause not_found. Postage is one Australia-wide price per item: the site has no postcode or country picker.

### How do I automatically get a Cash Converters Australia product on cashconverters.com.au?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/get-product

### Is there a cashconverters.com.au API to get a Cash Converters Australia product?

You do not need one. "Get a Cash Converters Australia product" drives the real cashconverters.com.au pages in a browser, so it works whether or not cashconverters.com.au offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, store, coupon, images, rating, details, currency, delivery, ships_to, warranty, condition, item_type, list_price, breadcrumbs, description, store_hours, store_phone, availability, review_count, store_address, shipping_price, condition_grade, delivery_options.

### Do I need to be logged in to cashconverters.com.au?

No. It only uses pages of cashconverters.com.au that are reachable without signing in.

### Does it change anything on cashconverters.com.au, or only read data?

It only reads. It looks things up on cashconverters.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.com.au/get-product
