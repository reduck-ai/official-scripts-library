# Get 1stDibs product

Automatically get 1stDibs product on 1stdibs.com. Read one 1stDibs item from its URL or its id (f_…, v_…, j_…): name, price in US dollars with its unit ("per item"), the struck price and sale label when on sale, pictures, condition, the shipping line (cost, carrier, arrival time) and the place it ships to, the estimated customs duties, the seller with their rating and review count, the specification table (creator, dimensions, materials, period, origin…), and the description. 1stDibs rates sellers, not items: the item's rating is null and the seller's is in seller_rating. A sold or removed item throws an error that says so.

- Site: 1stdibs.com
- Address: `reduck/1stdibs.com/get-product`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1stdibs.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/get-product
```

## Input

- `url` (string, required): The item's URL on 1stdibs.com, or its id (f_42538652).
- `country` (string, optional): A country code (US, FR, GB…) to quote shipping to, as picked in the page's Shipping to picker.
- `zipCode` (string, optional): A ZIP or postcode to quote shipping to, as typed in the page's Shipping to picker. Default: the place 1stDibs picks from the browser's address.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, optional)
- `price` (number | null, optional)
- `specs` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Null: 1stDibs rates sellers, not items (see seller_rating).
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `price_unit` (string | null, optional)
- `ships_from` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `seller_rating` (number | null, optional)
- `customs_duties` (string | null, optional)
- `shipping_price` (number | null, optional)
- `seller_review_count` (integer | null, optional)

## FAQ

### What does "Get 1stDibs product" do?

Read one 1stDibs item from its URL or its id (f_…, v_…, j_…): name, price in US dollars with its unit ("per item"), the struck price and sale label when on sale, pictures, condition, the shipping line (cost, carrier, arrival time) and the place it ships to, the estimated customs duties, the seller with their rating and review count, the specification table (creator, dimensions, materials, period, origin…), and the description. 1stDibs rates sellers, not items: the item's rating is null and the seller's is in seller_rating. A sold or removed item throws an error that says so.

### How do I automatically get 1stDibs product on 1stdibs.com?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/get-product

### Is there a 1stdibs.com API to get 1stDibs product?

You do not need one. "Get 1stDibs product" drives the real 1stdibs.com pages in a browser, so it works whether or not 1stdibs.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, zipCode.

### What does it return?

It returns id, url, name, price, specs, coupon, images, rating, seller, currency, delivery, discount, ships_to, condition, list_price, price_text, price_unit, ships_from, breadcrumbs, description, availability, review_count, seller_rating, customs_duties, shipping_price, seller_review_count.

### Do I need to be logged in to 1stdibs.com?

No. It only uses pages of 1stdibs.com that are reachable without signing in.

### Does it change anything on 1stdibs.com, or only read data?

It only reads. It looks things up on 1stdibs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1stdibs.com/get-product
