# Get Boots Ireland product

Automatically get Boots Ireland product on boots.ie. Read one product page of Boots Ireland (boots.ie) from its URL, as Search Boots Ireland products returns it: its name, brand, item codes, price in euro, the prices before a discount and the saving, size and unit price, promotions, the code to type or the Advantage Card offer to pay less, stock, delivery and click and collect lines, pictures, colours or sizes with the ones out of stock, Advantage Card points, description and its sections (how to use, ingredients), average rating and review count, and the newest reviews the page shows (up to 8). Prices and delivery are for Ireland. A page that no longer exists, is not a product, or sends to another product is refused with a clear error.

- Site: boots.ie
- Address: `reduck/boots.ie/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.ie/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.ie/get-product
```

## Input

- `url` (string, required): The product page on boots.ie, as Search Boots Ireland products returns it, e.g. https://www.boots.ie/olaplex-no4-strengthening-shampoo-250ml-10401541.

## Output

- `id` (string, required): The number at the end of the product's URL.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, without the coupon.
- `coupon` (string | null, required): What to do to pay less than the price, with what it saves and its condition, as the page writes it: type a code ("Use code HEALTHY15 to save 15 percent on selected Health and Wellness - online only") or use the Advantage Card ("Save 1/3 on selected Pampers with your Advantage Card"). Several are separated by "; ". Null when there is none. Every offer, multibuys included, is in promotions.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, to one decimal as the page shows it. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, with its price and condition ("Standard Delivery: €5 or free when you spend €100 or more").
- `in_stock` (boolean, required): Whether it can be bought online.
- `ships_to` (string | null, required): The country beside "Ship to" at the top of the page.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line when the page shows one ("Stock coming soon"), else the first line of its delivery options.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the delivery price depends on the basket total.
- `brand` (string | null, optional)
- `points` (string | null, optional): The points line ("Collect 6 points with this purchase").
- `saving` (string | null, optional): The saving line, as the page writes it ("Save €0.25").
- `details` (array, optional): The sections under the description (How to use, Ingredients, Hazards and Cautions).
- `options` (array, optional): The colours or sizes to choose from. Empty when there is no choice.
- `reviews` (array, optional)
- `list_price` (number | null, optional): The first price before the discount. Null when there is none.
- `price_text` (string | null, optional)
- `promotions` (array, optional): The promotions the page lists, codes included.
- `unit_price` (string | null, optional): As the page writes it ("0.2 L | €11.20 per 1L").
- `description` (string | null, optional)
- `product_code` (string | null, optional): The code the page shows beside the price.
- `stock_message` (string | null, optional): The full message of a product that cannot be bought online.
- `earlier_prices` (array, optional): Every price before the discount, in the page order: a product reduced twice shows two.
- `list_price_label` (string | null, optional): "Was" or "RRP", as the page writes it.
- `click_and_collect` (string | null, optional): The click and collect line, with its price and condition.
- `incentivized_review_count` (integer | null, optional): Reviewers who received an incentive, such as a free product.

## FAQ

### What does "Get Boots Ireland product" do?

Read one product page of Boots Ireland (boots.ie) from its URL, as Search Boots Ireland products returns it: its name, brand, item codes, price in euro, the prices before a discount and the saving, size and unit price, promotions, the code to type or the Advantage Card offer to pay less, stock, delivery and click and collect lines, pictures, colours or sizes with the ones out of stock, Advantage Card points, description and its sections (how to use, ingredients), average rating and review count, and the newest reviews the page shows (up to 8). Prices and delivery are for Ireland. A page that no longer exists, is not a product, or sends to another product is refused with a clear error.

### How do I automatically get Boots Ireland product on boots.ie?

Ask an AI agent connected to Reduck to run reduck/boots.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/get-product

### Is there a boots.ie API to get Boots Ireland product?

You do not need one. "Get Boots Ireland product" drives the real boots.ie pages in a browser, so it works whether or not boots.ie offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, coupon, images, points, rating, saving, details, options, reviews, currency, delivery, in_stock, ships_to, condition, list_price, price_text, promotions, unit_price, description, availability, product_code, review_count, stock_message, earlier_prices, shipping_price, list_price_label, click_and_collect, incentivized_review_count.

### Do I need to be logged in to boots.ie?

No. It only uses pages of boots.ie that are reachable without signing in.

### Does it change anything on boots.ie, or only read data?

It only reads. It looks things up on boots.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.ie/get-product
