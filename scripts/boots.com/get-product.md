# Get Boots product

Automatically get Boots product on boots.com. Read one Boots (boots.com, UK) product page from its URL, as Search Boots products returns it: its name, brand, item codes, price in GBP, the price before a discount and its label ("Was" or "Worth"), the saving, size and unit price, promotions, the code to type to pay less, stock, every delivery and collection option, pictures, colours or sizes with the ones out of stock, Advantage Card points, description and its sections (how to use, ingredients), average rating and review count, and the newest reviews the page shows (up to 8). Bundles are read too. Prices and delivery are for the UK, the only country boots.com delivers to. A page that no longer exists, is not a product, or sends to another product is refused with a clear error.

- Site: boots.com
- Address: `reduck/boots.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product
```

## Input

- `url` (string, required): The product page on boots.com, as Search Boots products returns it, e.g. https://www.boots.com/boots-anti-dandruff-ketoconazole-2-percent-w-w-shampoo-10311191.

## Output

- `id` (string, required): The number at the end of the product's URL, as Search Boots products gives it.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The code to type to pay less, with what it saves and its condition, as the page writes it ("Use code HEALTHY15 to save 15 percent on selected Health and Wellness - online only"). Null when there is none. Offers with no code are in promotions.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, to one decimal as the page shows it. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first home delivery line, with its price and its condition ("Standard Delivery: £3.95 or free when you spend £25 or more.").
- `in_stock` (boolean, required): Whether it can be bought online.
- `ships_to` (string | null, required): The country beside "Ship to" at the top of the page, by its name in Boots' country picker.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line when the page shows one ("Stock coming soon"), else the first line of its delivery options.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Boots' delivery price depends on the basket total.
- `brand` (string | null, optional)
- `points` (string | null, optional): The points line ("Collect 18 points with this purchase").
- `saving` (string | null, optional): The saving line, as the page writes it ("Save £1.70").
- `details` (array, optional): The sections under the description (How to use, Ingredients, Hazards and Cautions).
- `options` (array, optional): The colours or sizes to choose from. Empty when there is no choice.
- `reviews` (array, optional)
- `list_price` (number | null, optional): The first price before the discount. Null when there is none.
- `price_text` (string | null, optional)
- `promotions` (array, optional): The promotions the page lists, codes included.
- `unit_price` (string | null, optional): As the page writes it ("100 ML | £68.00 per 1L").
- `description` (string | null, optional)
- `product_code` (string | null, optional): The code the page shows beside the price.
- `stock_message` (string | null, optional): The full message of a product that cannot be bought online.
- `earlier_prices` (array, optional): Every price before the discount, in the page order: a product reduced twice shows two.
- `delivery_options` (array, optional): Every delivery and collection option of the page, in its order.
- `list_price_label` (string | null, optional): "Was" or "Worth", as the page writes it.
- `incentivized_review_count` (integer | null, optional): Reviewers who received an incentive, such as a free product.

## FAQ

### What does "Get Boots product" do?

Read one Boots (boots.com, UK) product page from its URL, as Search Boots products returns it: its name, brand, item codes, price in GBP, the price before a discount and its label ("Was" or "Worth"), the saving, size and unit price, promotions, the code to type to pay less, stock, every delivery and collection option, pictures, colours or sizes with the ones out of stock, Advantage Card points, description and its sections (how to use, ingredients), average rating and review count, and the newest reviews the page shows (up to 8). Bundles are read too. Prices and delivery are for the UK, the only country boots.com delivers to. A page that no longer exists, is not a product, or sends to another product is refused with a clear error.

### How do I automatically get Boots product on boots.com?

Ask an AI agent connected to Reduck to run reduck/boots.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product

### Is there a boots.com API to get Boots product?

You do not need one. "Get Boots product" drives the real boots.com pages in a browser, so it works whether or not boots.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, coupon, images, points, rating, saving, details, options, reviews, currency, delivery, in_stock, ships_to, condition, list_price, price_text, promotions, unit_price, description, availability, product_code, review_count, stock_message, earlier_prices, shipping_price, delivery_options, list_price_label, incentivized_review_count.

### Do I need to be logged in to boots.com?

No. It only uses pages of boots.com that are reachable without signing in.

### Does it change anything on boots.com, or only read data?

It only reads. It looks things up on boots.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.com/get-product
