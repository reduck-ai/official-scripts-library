# Get COS product

Automatically get COS product on cos.com. Read one product of COS (cos.com, the fashion brand) from its link or its product id, as Search COS products returns them. Returns its name, price, regular price and lowest price of the last 30 days when it is reduced, currency, pictures, colour, the sizes with their stock, the other colours with their price and link, description, fit, materials, care, where it is made, rating, review count, the latest reviews, and the delivery options with their price and time. country picks the store to buy from and its currency; without it, the store of the link, or the United Kingdom for an id. Some stores give no delivery price or time on the product: delivery and shipping_price are then null. availability is the stock line when it holds for the whole product, else the first delivery line. A product that the store does not sell fails with cause "not_found".

- Site: cos.com
- Address: `reduck/cos.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cos.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cos.com/get-product
```

## Input

- `product` (string, required): Link of a product page of cos.com, or a product id of 10 digits, for example 1294699003 (it includes the colour).
- `country` (string, optional): Country to deliver to, as a two-letter code (GB, US, DE, FR, NL, BE...). It picks the store, its price, stock and delivery, also when the link is of another store. Default: the store of the link, else GB.
- `language` (string, optional): Language of the store, for a country with several: de or en for DE, de, fr or en for CH, en or fr for CA. Default: that of the link, else the main one.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the product page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The country of the store.
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The regular price struck through beside the price. Null when the product is not reduced.
- `product_id` (string, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `care` (array, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `gender` (string | null, optional)
- `is_new` (boolean, optional)
- `details` (array, optional)
- `made_in` (array, optional)
- `on_sale` (boolean, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `materials` (array, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `product_type` (string | null, optional)
- `delivery_offer` (string | null, optional): The shop's offer on delivery, for example for members above a minimum spend.
- `delivery_options` (array, optional)
- `discount_percent` (number | null, optional)
- `lowest_historical_price` (number | null, optional): Lowest price of the last 30 days before the reduction, shown on reduced products.

## FAQ

### What does "Get COS product" do?

Read one product of COS (cos.com, the fashion brand) from its link or its product id, as Search COS products returns them. Returns its name, price, regular price and lowest price of the last 30 days when it is reduced, currency, pictures, colour, the sizes with their stock, the other colours with their price and link, description, fit, materials, care, where it is made, rating, review count, the latest reviews, and the delivery options with their price and time. country picks the store to buy from and its currency; without it, the store of the link, or the United Kingdom for an id. Some stores give no delivery price or time on the product: delivery and shipping_price are then null. availability is the stock line when it holds for the whole product, else the first delivery line. A product that the store does not sell fails with cause "not_found".

### How do I automatically get COS product on cos.com?

Ask an AI agent connected to Reduck to run reduck/cos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/get-product

### Is there a cos.com API to get COS product?

You do not need one. "Get COS product" drives the real cos.com pages in a browser, so it works whether or not cos.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, language.

### What does it return?

It returns url, care, name, brand, color, price, sizes, coupon, gender, images, is_new, rating, details, made_in, on_sale, reviews, category, currency, delivery, in_stock, ships_to, condition, materials, list_price, product_id, description, availability, other_colors, product_type, review_count, delivery_offer, shipping_price, delivery_options, discount_percent, lowest_historical_price.

### Do I need to be logged in to cos.com?

No. It only uses pages of cos.com that are reachable without signing in.

### Does it change anything on cos.com, or only read data?

It only reads. It looks things up on cos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cos.com/get-product
