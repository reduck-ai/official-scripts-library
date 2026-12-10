# Get a Back Market US product

Automatically get a Back Market US product on backmarket.com. Reads one refurbished product of Back Market US (backmarket.com/en-us) from its URL or its id, in the condition of the URL or the one given: title, variant, brand, model, category, condition, refurbished price, price new, price drop with its last lowest price, deal types, availability, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, color...) with the price and product id of each choice, and the reviews the page shows. Throws a user error for an unknown id.

- Site: backmarket.com
- Address: `reduck/backmarket.com/get-product`
- Updated: 2026-12-09 (v1)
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

## Output

- `id` (string, required)
- `url` (string, required)
- `brand` (string | null, optional)
- `grade` (string | null, optional): The condition shown, or null when none is selected (out of stock).
- `model` (string | null, optional)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional): The pickers of the page (condition, battery, storage, color...), each with its choices and their price.
- `reviews` (array, optional): The reviews the page shows.
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `subtitle` (string | null, optional)
- `price_new` (number | null, optional)
- `deal_types` (array, optional)
- `full_title` (string | null, optional)
- `grade_value` (string | null, optional)
- `availability` (string | null, optional): As the page declares it, for example InStock or OutOfStock.
- `review_count` (number | null, optional)
- `rating_details` (array, optional)
- `specifications` (array, optional)
- `discount_percent` (number | null, optional)
- `last_lowest_price` (number | null, optional): Last lowest price of a price drop, or null.
- `reviews_next_cursor` (string | null, optional): Not null when the product has more reviews than the page shows.

## FAQ

### What does "Get a Back Market US product" do?

Reads one refurbished product of Back Market US (backmarket.com/en-us) from its URL or its id, in the condition of the URL or the one given: title, variant, brand, model, category, condition, refurbished price, price new, price drop with its last lowest price, deal types, availability, images, rating and review count, ratings by topic, specifications, the options of the page (condition, battery, storage, color...) with the price and product id of each choice, and the reviews the page shows. Throws a user error for an unknown id.

### How do I automatically get a Back Market US product on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product

### Is there a backmarket.com API to get a Back Market US product?

You do not need one. "Get a Back Market US product" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Optional: id, url, grade.

### What does it return?

It returns id, url, brand, grade, model, price, title, images, rating, options, reviews, category, currency, subtitle, price_new, deal_types, full_title, grade_value, availability, review_count, rating_details, specifications, discount_percent, last_lowest_price, reviews_next_cursor.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/get-product
