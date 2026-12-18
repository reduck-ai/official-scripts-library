# Get JCPenney product

Automatically get JCPenney product on jcpenney.com. Read one jcpenney.com product page from its URL or its product id (ppr…, ppm…): name, brand, price of the selected item as the page shows it, price before the discount, percent off, price with a coupon code and that code, marketing label, rating and review count, pictures, the ship-to-home delivery line and stock line, breadcrumb, description, its spec bullets and each option (colour, size) with its values. Marketplace items are read the same way. Prices are in US dollars. A product that no longer exists fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: jcpenney.com
- Address: `reduck/jcpenney.com/get-product`
- Updated: 2026-12-17 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jcpenney.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/get-product
```

## Input

- `product` (string, required): The product's URL on jcpenney.com, or its id (for example ppr5007805931), as Search JCPenney products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first for the selected item (its sale or regular price).
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The ship-to-home option and its date, in the page's words, for example "Ship to Home Get it Saturday, Dec 19th - Thursday, Dec 24th".
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the page ("Hurry, 1 left!"), else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `brand` (string | null, optional)
- `web_id` (string | null, optional): The item number the page shows.
- `options` (array, optional)
- `features` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_type` (string | null, optional): As the site names it, for example SALE or ORIGINAL.
- `coupon_code` (string | null, optional)
- `description` (string | null, optional)
- `marketplace` (boolean, optional)
- `percent_off` (number | null, optional)
- `coupon_price` (number | null, optional)
- `question_count` (integer | null, optional)
- `marketing_label` (string | null, optional)

## FAQ

### What does "Get JCPenney product" do?

Read one jcpenney.com product page from its URL or its product id (ppr…, ppm…): name, brand, price of the selected item as the page shows it, price before the discount, percent off, price with a coupon code and that code, marketing label, rating and review count, pictures, the ship-to-home delivery line and stock line, breadcrumb, description, its spec bullets and each option (colour, size) with its values. Marketplace items are read the same way. Prices are in US dollars. A product that no longer exists fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get JCPenney product on jcpenney.com?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/get-product

### Is there a jcpenney.com API to get JCPenney product?

You do not need one. "Get JCPenney product" drives the real jcpenney.com pages in a browser, so it works whether or not jcpenney.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, rating, web_id, options, currency, delivery, features, condition, breadcrumb, list_price, price_type, coupon_code, description, marketplace, percent_off, availability, coupon_price, review_count, question_count, shipping_price, marketing_label.

### Do I need to be logged in to jcpenney.com?

No. It only uses pages of jcpenney.com that are reachable without signing in.

### Does it change anything on jcpenney.com, or only read data?

It only reads. It looks things up on jcpenney.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jcpenney.com/get-product
