# Get John Lewis product

Automatically get John Lewis product on johnlewis.com. Get a John Lewis product: price in pounds, rating, specifications, delivery options and every variant.

- Site: johnlewis.com
- Address: `reduck/johnlewis.com/get-product`
- Updated: 2026-12-21 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check prices and availability of one product. Give the product number or the link. Each colour or size gives its price, earlier price when reduced, availability and barcode, and its id for Add John Lewis product to basket. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/johnlewis.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/get-product
```

## Input

- `product` (string, required): John Lewis product number (product_id of Search John Lewis products, for example "112182670") or product link (https://www.johnlewis.com/<name>/p<number>).

## Output

- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Lowest price of the variants, in pounds sterling.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string, required)
- `delivery` (string | null, required): The standard delivery line the page shows, for example "Free standard delivery over £50, otherwise from £4.50".
- `messages` (array, required)
- `ships_to` (string | null, required): Null: John Lewis names no delivery place; it delivers in the UK only, with one promise for the whole country.
- `variants` (array, required)
- `condition` (string | null, required): Null: John Lewis states no condition on its products.
- `price_max` (number | null, required): Highest price of the variants, in pounds sterling.
- `categories` (array, required)
- `product_id` (string, required)
- `description` (string | null, required): Product description as plain text.
- `availability` (string | null, required): The stock line of the selected variant, in the site's words, for example "Currently in stock online".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Price of Standard Delivery, the first delivery option the page lists, in pounds sterling; 0 when free.
- `specifications` (array, required)
- `delivery_options` (array, required)

## FAQ

### What does "Get John Lewis product" do?

Read one product of the John Lewis UK store (johnlewis.com) by its product number or link. Returns the product number, link, name, brand, lowest and highest price in pounds sterling, rating, review count, description, category path, specifications, offer labels, the delivery and collection options with their prices, and every variant (colour or size) with its sku id, price, earlier price when reduced, availability, link and barcode. Pass a variant's sku id to Add John Lewis product to basket. An unknown product number, and a link that John Lewis answers with its "page not found" page, fail with an error that says so.

### How do I automatically get John Lewis product on johnlewis.com?

Ask an AI agent connected to Reduck to run reduck/johnlewis.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/get-product

### Is there a johnlewis.com API to get John Lewis product?

You do not need one. "Get John Lewis product" drives the real johnlewis.com pages in a browser, so it works whether or not johnlewis.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, currency, delivery, messages, ships_to, variants, condition, price_max, categories, product_id, description, availability, review_count, shipping_price, specifications, delivery_options.

### Do I need to be logged in to johnlewis.com?

No. It only uses pages of johnlewis.com that are reachable without signing in.

### Does it change anything on johnlewis.com, or only read data?

It only reads. It looks things up on johnlewis.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/johnlewis.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/johnlewis.com/get-product
