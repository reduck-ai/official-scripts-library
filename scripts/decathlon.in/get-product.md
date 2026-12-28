# Get Decathlon India product

Automatically get Decathlon India product on decathlon.in. Fetch one Decathlon India (decathlon.in) product page from its link or its id, as Search Decathlon India products returns them. Returns the name, brand, description, category, badges, rating and review count, the price the page shows, the MRP and the discount in Indian rupees, the offers of its Offers box (such as "Buy 2 @ ₹2199 & Save ₹399") in coupon, with each offer's title and terms, every picture of the colour the link opens, the seller, the sizes of that colour (each with its article id, label, price, MRP and whether it is in stock), the other colours with their link, the specifications, the reviews the page shows, and the delivery and store pickup lines of the page. Pass zipCode (an Indian pincode) to read these lines for that place, as the page's pincode picker sets it: ships_to names the place, Bangalore 560001 without it. A pincode the site does not know, and a link or id that is not a decathlon.in product, fail with an error that says so.

- Site: decathlon.in
- Address: `reduck/decathlon.in/get-product`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.in/get-product
```

## Input

- `id` (string, optional): The id in a product link (the number after /p/).
- `url` (string, optional): A decathlon.in product link (/p/<id>/<slug>), as Search Decathlon India products returns.
- `zipCode` (string, optional): An Indian pincode of 6 digits (110001), the place to deliver to. Without it, the site's default: Bangalore 560001.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): The offers of the page's "Offers" box under the price, in its words ("Buy 2 @ ₹2199 & Save ₹399"), several joined with "; ". Null when the page shows none.
- `images` (array, optional)
- `pickup` (string | null, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional): Each offer of the page's "View all offers" panel.
- `description` (string | null, optional)
- `store_count` (integer | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Decathlon India product" do?

Fetch one Decathlon India (decathlon.in) product page from its link or its id, as Search Decathlon India products returns them. Returns the name, brand, description, category, badges, rating and review count, the price the page shows, the MRP and the discount in Indian rupees, the offers of its Offers box (such as "Buy 2 @ ₹2199 & Save ₹399") in coupon, with each offer's title and terms, every picture of the colour the link opens, the seller, the sizes of that colour (each with its article id, label, price, MRP and whether it is in stock), the other colours with their link, the specifications, the reviews the page shows, and the delivery and store pickup lines of the page. Pass zipCode (an Indian pincode) to read these lines for that place, as the page's pincode picker sets it: ships_to names the place, Bangalore 560001 without it. A pincode the site does not know, and a link or id that is not a decathlon.in product, fail with an error that says so.

### How do I automatically get Decathlon India product on decathlon.in?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/get-product

### Is there a decathlon.in API to get Decathlon India product?

You do not need one. "Get Decathlon India product" drives the real decathlon.in pages in a browser, so it works whether or not decathlon.in offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, sizes, badges, colors, coupon, images, pickup, rating, seller, reviews, category, currency, delivery, discount, in_stock, ships_to, condition, list_price, promotions, description, store_count, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to decathlon.in?

No. It only uses pages of decathlon.in that are reachable without signing in.

### Does it change anything on decathlon.in, or only read data?

It only reads. It looks things up on decathlon.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.in/get-product
