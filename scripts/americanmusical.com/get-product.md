# Get American Musical Supply product

Automatically get American Musical Supply product on americanmusical.com. Read one product page of americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, from its URL. Returns name, brand, item number, price, special offer line and the earlier price it names, badges, condition, stock line, delivery line and shipping price, pictures, rating, review count and the reviews the page shows, payment plans, reward points, options (condition, color, version) with what is selected, every variant with its price and URL, specifications, description and breadcrumb. A product with several variants opens on one of them: the ?sku= of the URL chooses it, and sku and url say which one was read. The shop has no place picker: it works out the ZIP code from the visitor's address and names no place, so ships_to is null. A URL that is not a product fails with an error that says so.

- Site: americanmusical.com
- Address: `reduck/americanmusical.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanmusical.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/get-product
```

## Input

- `url` (string, required): The product's page, as search-products gives it, for example https://www.americanmusical.com/p/shure-sm58-dynamic-vocal-microphone?sku=SHU-SM58LC. Its sku part chooses the variant.

## Output

- `id` (string, required)
- `sku` (string | null, required): The item number of the variant read.
- `url` (string, required): The page of the variant read.
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows for the variant read, in currency. Null when it shows none.
- `badges` (array, required): The badges above the name, for example Sale, Rebate or Minor Blemish.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `options` (array, required)
- `reviews` (array, required): The reviews the page shows first.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery date line ("Get It Tomorrow, January 1st"), which the shop draws only at the hours when it can give a date, else the shipping line of the product ("Fast & Free Shipping").
- `services` (array, required): What the page promises with the product, for example "45 Day return" or "Free 12 Month Extended Warranty".
- `ships_to` (string | null, required): Null: the page names no place.
- `variants` (array, required): Every variant on sale, with its own price and URL. Empty when the product has none.
- `condition` (string | null, required): The condition selected on the page, for example "New" or "Non-Factory Sealed", else its condition badge. Null when the page states none.
- `was_price` (number | null, required): The earlier price that special_offer names ("$50.00 Price Drop! Was $599.00" is 599). Null when it names none.
- `attributes` (object, required): The short rows of the specifications, such as the item number, the manufacturer part number and the UPC.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price the page strikes through. Null when it strikes none: the shop writes the earlier price in special_offer instead, which was_price gives.
- `price_text` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the variant read, for example "In Stock!" or "Low Stock, Only 1 Left!", else its delivery date line.
- `review_count` (integer | null, required)
- `payment_plans` (array, required)
- `reward_points` (string | null, required)
- `special_offer` (string | null, required): The offer line beside the price. It is already in price.
- `shipping_price` (number | null, required): 0 when the page says the product ships free. Null when it does not.
- `specifications` (string | null, required)

## FAQ

### What does "Get American Musical Supply product" do?

Read one product page of americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, from its URL. Returns name, brand, item number, price, special offer line and the earlier price it names, badges, condition, stock line, delivery line and shipping price, pictures, rating, review count and the reviews the page shows, payment plans, reward points, options (condition, color, version) with what is selected, every variant with its price and URL, specifications, description and breadcrumb. A product with several variants opens on one of them: the ?sku= of the URL chooses it, and sku and url say which one was read. The shop has no place picker: it works out the ZIP code from the visitor's address and names no place, so ships_to is null. A URL that is not a product fails with an error that says so.

### How do I automatically get American Musical Supply product on americanmusical.com?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/get-product

### Is there a americanmusical.com API to get American Musical Supply product?

You do not need one. "Get American Musical Supply product" drives the real americanmusical.com pages in a browser, so it works whether or not americanmusical.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, brand, price, badges, coupon, images, rating, options, reviews, currency, delivery, services, ships_to, variants, condition, was_price, attributes, breadcrumb, list_price, price_text, description, availability, review_count, payment_plans, reward_points, special_offer, shipping_price, specifications.

### Do I need to be logged in to americanmusical.com?

No. It only uses pages of americanmusical.com that are reachable without signing in.

### Does it change anything on americanmusical.com, or only read data?

It only reads. It looks things up on americanmusical.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanmusical.com/get-product
