# Get Altitude Sports product

Automatically get Altitude Sports product on altitude-sports.com. Read one product of Altitude Sports (Canadian outdoor store, prices in CAD) from its URL: name, brand, price of the colour the page shows first and its price before a discount, discount, pictures, colours with their sizes and which are in stock, the delivery line, rating, review count, the reviews on the page, description and breadcrumbs. A URL of a product the store no longer has fails with cause not_found.

- Site: altitude-sports.com
- Address: `reduck/altitude-sports.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altitude-sports.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/get-product
```

## Input

- `url` (string, required): The product's URL on altitude-sports.com (https://www.altitude-sports.com/p/<slug>), as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `colour` (string | null, optional)
- `coupon` (string | null, optional): The member offers the page shows, one a line, in its words ("Include our Lifetime Membership for $20 to save 10% & get free returns."). price never includes them. Null when the page shows none.
- `rating` (number | null, optional)
- `colours` (array, optional)
- `reviews` (array, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional): Null: the store ships within Canada only and its delivery line names no place.
- `condition` (string | null, optional): Null: the store sells new items and states no condition.
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): Null: the page states free shipping only above an order amount.

## FAQ

### What does "Get Altitude Sports product" do?

Read one product of Altitude Sports (Canadian outdoor store, prices in CAD) from its URL: name, brand, price of the colour the page shows first and its price before a discount, discount, pictures, colours with their sizes and which are in stock, the delivery line, rating, review count, the reviews on the page, description and breadcrumbs. A URL of a product the store no longer has fails with cause not_found.

### How do I automatically get Altitude Sports product on altitude-sports.com?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/get-product

### Is there a altitude-sports.com API to get Altitude Sports product?

You do not need one. "Get Altitude Sports product" drives the real altitude-sports.com pages in a browser, so it works whether or not altitude-sports.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, badge, brand, price, sizes, colour, coupon, images, rating, colours, reviews, currency, delivery, in_stock, ships_to, condition, list_price, breadcrumbs, description, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to altitude-sports.com?

No. It only uses pages of altitude-sports.com that are reachable without signing in.

### Does it change anything on altitude-sports.com, or only read data?

It only reads. It looks things up on altitude-sports.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altitude-sports.com/get-product
