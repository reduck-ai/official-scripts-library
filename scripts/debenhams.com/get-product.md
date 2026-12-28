# Get Debenhams product

Automatically get Debenhams product on debenhams.com. Read one product of Debenhams (debenhams.com, the United Kingdom store) from its link or its product id, as search-products and list_deals return them. Returns the name, brand, price in pounds, the price before the discount and its label, the coupon (the promotion code to type and what it saves, not taken off price), every picture, the delivery options with date and price, the marketplace seller, rating with its breakdown and review count, description, care details, the colours with their stock, and each size of the colour shown with its stock and price. The colour of the link is the one read, or the one given in colour. When sizes differ in price, price is the lowest one and price_text says "From". delivery is the first delivery option of the page and shipping_price its price; availability is "Out of Stock" when the colour is sold out, else the stock line of the page, such as "Only 1 left in stock", else the delivery line. condition is the Preloved label of second-hand products. The site has no postcode or country setting, so ships_to is null. A product or a colour that does not exist fails with cause "not_found".

- Site: debenhams.com
- Address: `reduck/debenhams.com/get-product`
- Updated: 2026-12-27 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/debenhams.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/debenhams.com/get-product
```

## Input

- `url` (string, optional): The link of the product page on debenhams.com. Give url or product_id.
- `colour` (string, optional): The colour to read, by its name in colours. Default: the colour of the link, else the one the site shows first.
- `product_id` (string, optional): The product id, for example GZZ69371. Give url or product_id.

## Output

- `url` (string, required): The page of the product, for the colour read.
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows, in pounds, without the coupon: the lowest one when price_text says From.
- `sizes` (array, required): The sizes of the colour read.
- `colour` (string | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, as the page says it, for example "Extra 10% Off Selected Top Fashion Brands | Use Code: FASHION". Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required): The pictures of the colour read, main one first.
- `rating` (number | null, required): Average out of 5. Null when nobody rated the product.
- `seller` (string | null, required): The marketplace shop that sells and delivers the product. Null when the page names none.
- `colours` (array, required)
- `details` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option, for example "26th Dec UK Next Day Delivery · Order by midnight £5.99". Null when the page shows none.
- `features` (array, required)
- `ships_to` (string | null, required): Null: the site names no delivery place.
- `condition` (string | null, required): The label the site puts on second-hand products, "Preloved". Null when the page states no condition.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price before the discount, struck through on the page. Null when there is none.
- `price_text` (string | null, required)
- `product_id` (string, required)
- `promotions` (array, required): Every line of the page's promotion area, coupons and others, for example "Over 99% Of Orders Delivered On Time". They are not taken off price.
- `description` (string | null, required)
- `availability` (string | null, required): "Out of Stock" when the page says so, else its stock line, for example "Only 1 left in stock", else the first delivery option.
- `review_count` (integer | null, required)
- `return_policy` (string | null, required)
- `discount_label` (string | null, required): As the page shows it, for example "Save 20%".
- `shipping_price` (number | null, required): The price of the first delivery option, in pounds. Null when the page shows none.
- `delivery_options` (array, required): The delivery options the page shows, fastest first.
- `rating_breakdown` (array, required)

## FAQ

### What does "Get Debenhams product" do?

Read one product of Debenhams (debenhams.com, the United Kingdom store) from its link or its product id, as search-products and list_deals return them. Returns the name, brand, price in pounds, the price before the discount and its label, the coupon (the promotion code to type and what it saves, not taken off price), every picture, the delivery options with date and price, the marketplace seller, rating with its breakdown and review count, description, care details, the colours with their stock, and each size of the colour shown with its stock and price. The colour of the link is the one read, or the one given in colour. When sizes differ in price, price is the lowest one and price_text says "From". delivery is the first delivery option of the page and shipping_price its price; availability is "Out of Stock" when the colour is sold out, else the stock line of the page, such as "Only 1 left in stock", else the delivery line. condition is the Preloved label of second-hand products. The site has no postcode or country setting, so ships_to is null. A product or a colour that does not exist fails with cause "not_found".

### How do I automatically get Debenhams product on debenhams.com?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/get-product

### Is there a debenhams.com API to get Debenhams product?

You do not need one. "Get Debenhams product" drives the real debenhams.com pages in a browser, so it works whether or not debenhams.com offers an API for this.

### What information do I need to provide?

Optional: url, colour, product_id.

### What does it return?

It returns url, name, brand, price, sizes, colour, coupon, images, rating, seller, colours, details, currency, delivery, features, ships_to, condition, breadcrumb, list_price, price_text, product_id, promotions, description, availability, review_count, return_policy, discount_label, shipping_price, delivery_options, rating_breakdown.

### Do I need to be logged in to debenhams.com?

No. It only uses pages of debenhams.com that are reachable without signing in.

### Does it change anything on debenhams.com, or only read data?

It only reads. It looks things up on debenhams.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/debenhams.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/debenhams.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/debenhams.com/get-product
