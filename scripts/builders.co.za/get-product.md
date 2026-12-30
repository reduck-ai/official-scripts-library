# Get Builders South Africa product

Automatically get Builders South Africa product on builders.co.za. Fetch one product page of Builders (builders.co.za), the South African home improvement and hardware retailer, by its URL or its product ID. Returns name, brand, price in rand, list_price before a reduction, the deal with its end date, stock line, delivery and pickup lines, returns line, pictures, rating with its breakdown, review count, the reviews the page shows first, breadcrumb, highlights, description and specifications. zipCode sets the postal code of the shopper, else Strubensvalley, 1724, the site's default, and ships_to names the place: stock and some prices depend on it. shipping_price is 0 when the page says the product is eligible for free delivery on its own, and null otherwise, because the page then shows no delivery price: delivery gives the page's words, such as free delivery on online orders over R500. A product that does not exist fails with a not_found error.

- Site: builders.co.za
- Address: `reduck/builders.co.za/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/builders.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/builders.co.za/get-product
```

## Input

- `product` (string, required): The product's URL on builders.co.za, or its product ID, for example 850005057.
- `zipCode` (string, optional): A South African postal code to deliver to, for example 8001. Without it, 1724 (Strubensvalley, Roodepoort).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the site shows no coupon on a product page.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the site sells new products and states no condition.
- `list_price` (number | null, required): The struck-through price. Null when the page shows none.
- `availability` (string | null, required): Out of stock, else the page's delivery line, else its pickup line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `deal` (object | null, optional)
- `brand` (string | null, optional)
- `pickup` (string | null, optional)
- `reviews` (array | null, optional): The first reviews with a text that the page shows, 3 at most. Null when they could not be read.
- `in_stock` (boolean | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_note` (string | null, optional): The page's note on a price that depends on the store.
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `online_only` (boolean, optional)
- `return_policy` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of ratings for each number of stars.

## FAQ

### What does "Get Builders South Africa product" do?

Fetch one product page of Builders (builders.co.za), the South African home improvement and hardware retailer, by its URL or its product ID. Returns name, brand, price in rand, list_price before a reduction, the deal with its end date, stock line, delivery and pickup lines, returns line, pictures, rating with its breakdown, review count, the reviews the page shows first, breadcrumb, highlights, description and specifications. zipCode sets the postal code of the shopper, else Strubensvalley, 1724, the site's default, and ships_to names the place: stock and some prices depend on it. shipping_price is 0 when the page says the product is eligible for free delivery on its own, and null otherwise, because the page then shows no delivery price: delivery gives the page's words, such as free delivery on online orders over R500. A product that does not exist fails with a not_found error.

### How do I automatically get Builders South Africa product on builders.co.za?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/get-product

### Is there a builders.co.za API to get Builders South Africa product?

You do not need one. "Get Builders South Africa product" drives the real builders.co.za pages in a browser, so it works whether or not builders.co.za offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, ean, url, deal, name, brand, price, coupon, images, pickup, rating, reviews, currency, delivery, in_stock, ships_to, condition, attributes, breadcrumb, highlights, list_price, price_note, product_id, description, online_only, availability, review_count, return_policy, shipping_price, rating_breakdown.

### Do I need to be logged in to builders.co.za?

No. It only uses pages of builders.co.za that are reachable without signing in.

### Does it change anything on builders.co.za, or only read data?

It only reads. It looks things up on builders.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/builders.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/builders.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/builders.co.za/get-product
