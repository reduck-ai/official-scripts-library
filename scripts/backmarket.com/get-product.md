# Get a Back Market US product

Automatically get a Back Market US product on backmarket.com. Reads one refurbished product of Back Market US (backmarket.com/en-us) from its URL or its id, in the condition of the URL or the one given, for delivery to a ZIP code when one is given: name, variant, brand, model, category, condition, refurbished price, the price new the page strikes through, the coupon that lowers the price (a discount taken off at checkout, with its code), price drop with its last lowest price, availability, the standard and express delivery lines with their dates, the delivery price, the place they are for, seller, warranty, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, color...) with the price and product id of each choice, and the reviews the page shows. Throws a user error for an unknown id or ZIP code.

- Site: backmarket.com
- Address: `reduck/backmarket.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product
```

## Input

- `id` (string, optional): The product id (the UUID at the end of its URL), as search-products returns it.
- `url` (string, optional): A Back Market US product page (backmarket.com/en-us/p/...), as search-products and list_deals return it. Give url or id.
- `grade` (string, optional): Condition to show, by its grade_value from options (for example 9 Premium, 10 Excellent, 11 Good, 12 Fair). Omit for the grade in the URL, or the page's default.
- `zipCode` (string, optional): ZIP code of the United States to deliver to, for example 10001: the delivery dates and prices are then for it. Omit for the page's estimate with no place.

## Output

- `id` (string, required)
- `url` (string, required)
- `images` (array, required): The pictures of the gallery, main one first.
- `name` (string | null, optional): The name as the page writes it.
- `brand` (string | null, optional)
- `grade` (string | null, optional): The condition shown, or null when none is selected (out of stock).
- `model` (string | null, optional)
- `price` (number | null, optional): The price of the offer the page shows, in US dollars, without the coupon. Null when out of stock.
- `title` (string | null, optional)
- `coupon` (string | null, optional): What makes the product cheaper than price, in the site's words with its condition: a discount taken off at checkout, or a code of the site's top banner that is for the product's category. Several are separated by " | ". Null when there is none.
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `options` (array, optional): The pickers of the page (condition, battery, storage, color...), each with its choices and their price.
- `reviews` (array, optional): The reviews the page shows.
- `category` (string | null, optional)
- `currency` (string | null, optional): USD. Null when price is null.
- `delivery` (string | null, optional): The standard delivery line of the offer, in the page's words, with its cost and dates (Free delivery by Dec 30 - 31). Null when the page shows none.
- `ships_to` (string | null, optional): The place the page names for its delivery line (Ship to 10001). Null when no ZIP code is set: the page then names none.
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
- `stock_status` (string | null, optional): The stock code the page declares, for example InStock or OutOfStock.
- `discount_code` (string | null, optional): The code of the discount taken off at checkout, or null.
- `rating_details` (array, optional)
- `seller_comment` (string | null, optional)
- `shipping_price` (number | null, optional): What the standard delivery adds to price, in US dollars: 0 when it is free. Null when the page shows no delivery.
- `specifications` (array, optional)
- `discount_percent` (number | null, optional)
- `express_delivery` (string | null, optional): The express delivery line, in the page's words, with its price (Express delivery by Dec 29 - 30 from $5.00). Null when the seller offers none.
- `checkout_discount` (number | null, optional): The amount in US dollars taken off at checkout, or null.
- `last_lowest_price` (number | null, optional): Last lowest price of a price drop, or null.
- `reviews_next_cursor` (string | null, optional): Not null when the product has more reviews than the page shows.

## FAQ

### What does "Get a Back Market US product" do?

Reads one refurbished product of Back Market US (backmarket.com/en-us) from its URL or its id, in the condition of the URL or the one given, for delivery to a ZIP code when one is given: name, variant, brand, model, category, condition, refurbished price, the price new the page strikes through, the coupon that lowers the price (a discount taken off at checkout, with its code), price drop with its last lowest price, availability, the standard and express delivery lines with their dates, the delivery price, the place they are for, seller, warranty, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, color...) with the price and product id of each choice, and the reviews the page shows. Throws a user error for an unknown id or ZIP code.

### How do I automatically get a Back Market US product on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product

### Is there a backmarket.com API to get a Back Market US product?

You do not need one. "Get a Back Market US product" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Optional: id, url, grade, zipCode.

### What does it return?

It returns id, url, name, brand, grade, model, price, title, coupon, images, rating, seller, options, reviews, category, currency, delivery, ships_to, subtitle, warranty, condition, price_new, deal_types, full_title, list_price, grade_value, availability, review_count, stock_status, discount_code, rating_details, seller_comment, shipping_price, specifications, discount_percent, express_delivery, checkout_discount, last_lowest_price, reviews_next_cursor.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/get-product
