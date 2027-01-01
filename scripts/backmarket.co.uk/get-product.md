# Get a Back Market UK product

Automatically get a Back Market UK product on backmarket.co.uk. Reads one product of Back Market UK (backmarket.co.uk) from its URL or its id, in the condition of the URL or the one given: name, variant, brand, model, category, condition, price in GBP, the price new the page strikes through, the coupon that lowers the price (a discount taken off at checkout, or a code of the site's banner for its category), price drop with its last lowest price, availability, the standard and express delivery lines with their dates, the delivery price, seller, warranty, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, colour...) with the price and product id of each choice, and the reviews the page shows. Delivery is for the United Kingdom: the site has no postcode picker. Throws a user error for an unknown id.

- Site: backmarket.co.uk
- Address: `reduck/backmarket.co.uk/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/get-product
```

## Input

- `id` (string, optional): The product id (the UUID at the end of its URL), as search-products returns it.
- `url` (string, optional): A Back Market UK product page (backmarket.co.uk/en-gb/p/...), as search-products and list_deals return it. Give url or id.
- `grade` (string, optional): Condition to show, by its grade_value from options (for example 9 Premium, 10 Excellent, 11 Good, 12 Fair). Omit for the grade in the URL, or the page's default.

## Output

- `id` (string, required)
- `url` (string, required)
- `images` (array, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): The price of the offer the page shows, in pounds, without the coupon. Null when out of stock.
- `coupon` (string | null, optional): What makes the product cheaper than price, in the site's words with its condition: a discount taken off at checkout, or a code of the site's top banner that is for the product's category. Several are separated by " | ". Null when there is none.
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional): GBP. Null when price is null.
- `delivery` (string | null, optional): The standard delivery line of the offer, in the page's words, with its cost and dates. Null when the page shows none.
- `ships_to` (string | null, optional): Null: the page names no delivery place, its delivery is one promise for the United Kingdom.
- `subtitle` (string | null, optional)
- `warranty` (string | null, optional)
- `condition` (string | null, optional): The condition of the offer of price, in the site's words (Premium, Excellent, Good, Fair). Null when out of stock.
- `price_new` (number | null, optional)
- `deal_types` (array, optional)
- `full_title` (string | null, optional)
- `list_price` (number | null, optional): The price the page strikes through beside price: the price of the item new. Null when it strikes none.
- `grade_value` (string | null, optional)
- `availability` (string | null, optional): The stock line of the offer when the page shows one, else its delivery line, in the page's words. Null when the page shows neither.
- `review_count` (number | null, optional)
- `stock_status` (string | null, optional)
- `discount_code` (string | null, optional)
- `rating_details` (array, optional)
- `seller_comment` (string | null, optional)
- `shipping_price` (number | null, optional): What the standard delivery adds to price, in pounds: 0 when it is free. Null when the page shows no delivery.
- `specifications` (array, optional)
- `discount_percent` (number | null, optional)
- `express_delivery` (string | null, optional)
- `checkout_discount` (number | null, optional)
- `last_lowest_price` (number | null, optional)
- `reviews_next_cursor` (string | null, optional)

## FAQ

### What does "Get a Back Market UK product" do?

Reads one product of Back Market UK (backmarket.co.uk) from its URL or its id, in the condition of the URL or the one given: name, variant, brand, model, category, condition, price in GBP, the price new the page strikes through, the coupon that lowers the price (a discount taken off at checkout, or a code of the site's banner for its category), price drop with its last lowest price, availability, the standard and express delivery lines with their dates, the delivery price, seller, warranty, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, colour...) with the price and product id of each choice, and the reviews the page shows. Delivery is for the United Kingdom: the site has no postcode picker. Throws a user error for an unknown id.

### How do I automatically get a Back Market UK product on backmarket.co.uk?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/get-product

### Is there a backmarket.co.uk API to get a Back Market UK product?

You do not need one. "Get a Back Market UK product" drives the real backmarket.co.uk pages in a browser, so it works whether or not backmarket.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url, grade.

### What does it return?

It returns id, url, name, brand, model, price, coupon, images, rating, seller, options, reviews, category, currency, delivery, ships_to, subtitle, warranty, condition, price_new, deal_types, full_title, list_price, grade_value, availability, review_count, stock_status, discount_code, rating_details, seller_comment, shipping_price, specifications, discount_percent, express_delivery, checkout_discount, last_lowest_price, reviews_next_cursor.

### Do I need to be logged in to backmarket.co.uk?

No. It only uses pages of backmarket.co.uk that are reachable without signing in.

### Does it change anything on backmarket.co.uk, or only read data?

It only reads. It looks things up on backmarket.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.co.uk/get-product
