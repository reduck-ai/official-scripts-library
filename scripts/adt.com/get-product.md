# Get ADT product

Automatically get ADT product on adt.com. Fetch one product of ADT's online shop (ADT Blu) by its id or its URL: name, description, price, price before a discount, pictures, rating, number of reviews and the reviews on its page, tags, colors, the shipping line, the monthly monitoring plan ADT adds with its price, what the product requires (many sensors and accessories are sold only with a base kit), the optional protection plan, and the page's sections (what's included, benefits, requirements, installation, specs). price is the one-time price of the equipment; monitoring_plan gives what is paid each month beside it. A product that does not exist, or a link that now opens another product, fails with an error that says so.

- Site: adt.com
- Address: `reduck/adt.com/get-product`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adt.com/get-product
```

## Input

- `id` (string, optional): The product's id, from Search ADT products (for example doorbell-camera). Give id or url.
- `url` (string, optional): The URL of the product's page on adt.com. Give id or url.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional): The reference the page declares to search engines; the page does not draw it.
- `tags` (array, optional)
- `price` (number | null, optional): The one-time price of the equipment.
- `coupon` (string | null, optional): Null: a product page shows no coupon.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when no one rated it.
- `reviews` (array | null, optional): The reviews on the page, highest rating first, 8 at most. Empty for Build My System, whose page draws none. Null when they did not load.
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `sections` (array, optional)
- `ships_to` (string | null, optional): Null: the page names no delivery place.
- `variants` (array, optional): The colors to choose from, when there are several.
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional): The price struck through beside price. Null when there is none.
- `pre_header` (string | null, optional): For example New product.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The shop's shipping line, as the page shows no stock line. Null when stock_status is another value than InStock.
- `review_count` (integer | null, optional): ADT counts the reviews of several products together for most of them: originally_posted_on of a review names its own.
- `stock_status` (string | null, optional): The stock the page declares to search engines, for example InStock.
- `announcements` (array, optional)
- `reviews_error` (string | null, optional): Why reviews is null. Null when the reviews loaded.
- `included_items` (array, optional): For Build My System only: what the base package holds.
- `shipping_price` (number | null, optional): 0 when the shop says shipping is free with no condition.
- `list_price_text` (string | null, optional)
- `monitoring_plan` (object | null, optional): The monthly plan ADT adds to the product. Null when the page shows none.
- `protection_plan` (object | null, optional): The optional device protection plan.
- `purchase_options` (array, optional): The words of the page's buying buttons.
- `selected_variant` (string | null, optional): The name of the color that price and images are for.
- `purchase_requirement` (string | null, optional): What the product must be bought with, for example a base kit.

## FAQ

### What does "Get ADT product" do?

Fetch one product of ADT's online shop (ADT Blu) by its id or its URL: name, description, price, price before a discount, pictures, rating, number of reviews and the reviews on its page, tags, colors, the shipping line, the monthly monitoring plan ADT adds with its price, what the product requires (many sensors and accessories are sold only with a base kit), the optional protection plan, and the page's sections (what's included, benefits, requirements, installation, specs). price is the one-time price of the equipment; monitoring_plan gives what is paid each month beside it. A product that does not exist, or a link that now opens another product, fails with an error that says so.

### How do I automatically get ADT product on adt.com?

Ask an AI agent connected to Reduck to run reduck/adt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/get-product

### Is there a adt.com API to get ADT product?

You do not need one. "Get ADT product" drives the real adt.com pages in a browser, so it works whether or not adt.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, tags, price, coupon, images, rating, reviews, currency, delivery, sections, ships_to, variants, condition, list_price, pre_header, price_text, description, availability, review_count, stock_status, announcements, reviews_error, included_items, shipping_price, list_price_text, monitoring_plan, protection_plan, purchase_options, selected_variant, purchase_requirement.

### Do I need to be logged in to adt.com?

No. It only uses pages of adt.com that are reachable without signing in.

### Does it change anything on adt.com, or only read data?

It only reads. It looks things up on adt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adt.com/get-product
