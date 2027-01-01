# Get Aajjo product

Automatically get Aajjo product on aajjo.com. Read one product or service page of Aajjo.com, an Indian marketplace of manufacturers and suppliers, by its link or id. Returns its name, price in Indian rupees and its unit, price before a discount, pictures, star rating, specifications, description, category path, stock line and condition when the seller gives them, whether it can be bought online and from which quantity, its seller (name, location, GST number, rating, badge, member since) and the reviews on the page. The price is null when the seller asks buyers to request one. The site shows no delivery price, delivery date or number of ratings, so those fields are null. A product that the site does not have fails with an error that says so.

- Site: aajjo.com
- Address: `reduck/aajjo.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aajjo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aajjo.com/get-product
```

## Input

- `url` (string, required): The link of the product's page (https://www.aajjo.com/product/tiger-safety-shoes), or its id, as Search Aajjo products gives them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in currency, for one price_unit. Null when the page shows none (price on request).
- `coupon` (string | null, required): Null: the site has no coupons.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Stars of the product out of 5. Null when the page shows none.
- `seller` (object, required)
- `buy_now` (boolean, required): True when the page has a button to buy online. Otherwise a buyer contacts the seller.
- `reviews` (array, required): The reviews on the page. Empty when it shows none.
- `currency` (string | null, required): INR. Null when price is null.
- `delivery` (string | null, required): Null: the site shows no delivery line.
- `discount` (string | null, required): The discount as the page writes it, for example "47.19% Off".
- `ships_to` (string | null, required): Null: the site names no place of delivery.
- `condition` (string | null, required): The condition that the seller gives, for example "New". Null when the page shows none.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none.
- `price_text` (string | null, required): The words of the page for price, for example "₹ 50,000 / Piece".
- `price_unit` (string | null, required): What the price is for, in the page's words, for example "Piece". Null when the page names none.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line that the seller gives, for example "In Stock". Null when the page shows none.
- `min_quantity` (integer | null, required): The quantity that the page starts an online order from. Null when the page sells nothing online.
- `review_count` (integer | null, required): Null: the page shows no number of ratings. reviews holds the reviews it lists.
- `shipping_price` (number | null, required): Null: the site shows no delivery price.
- `specifications` (array, required)

## FAQ

### What does "Get Aajjo product" do?

Read one product or service page of Aajjo.com, an Indian marketplace of manufacturers and suppliers, by its link or id. Returns its name, price in Indian rupees and its unit, price before a discount, pictures, star rating, specifications, description, category path, stock line and condition when the seller gives them, whether it can be bought online and from which quantity, its seller (name, location, GST number, rating, badge, member since) and the reviews on the page. The price is null when the seller asks buyers to request one. The site shows no delivery price, delivery date or number of ratings, so those fields are null. A product that the site does not have fails with an error that says so.

### How do I automatically get Aajjo product on aajjo.com?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/get-product

### Is there a aajjo.com API to get Aajjo product?

You do not need one. "Get Aajjo product" drives the real aajjo.com pages in a browser, so it works whether or not aajjo.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, coupon, images, rating, seller, buy_now, reviews, currency, delivery, discount, ships_to, condition, breadcrumb, list_price, price_text, price_unit, description, availability, min_quantity, review_count, shipping_price, specifications.

### Do I need to be logged in to aajjo.com?

No. It only uses pages of aajjo.com that are reachable without signing in.

### Does it change anything on aajjo.com, or only read data?

It only reads. It looks things up on aajjo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aajjo.com/get-product
