# Get DHgate product

Automatically get DHgate product on dhgate.com. Read one DHgate product from its item code or its URL: title, badges, seller and store, rating and review count, category path, images, description, feature lines and spec attributes, the price and the price before a discount with every quantity tier, the discount and its end, minimum and maximum order, stock and the warehouse it ships from, the variant options (with their pictures) and every variant with its sku id and stock, and the shipping to the browser's country (method, cost, delivery days and dates) and the return days. Prices, stock and shipping are those of the variant DHgate selects, named in selected_sku_id and in each option's selected value. Prices are in the currency the product page shows, given as currency. An item code DHgate does not have is refused with an error that says so.

- Site: dhgate.com
- Address: `reduck/dhgate.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/get-product
```

## Input

- `url` (string, optional): The product's page, https://www.dhgate.com/product/<name>/<item code>.html. Give this or item_code.
- `item_code` (string, optional): DHgate's item code of the product, e.g. 1126506693 (item_code of search-products or list_deals). Give this or url.

## Output

- `url` (string, required)
- `price` (number | null, required): Price of one unit at the first quantity tier, for the selected variant.
- `title` (string | null, required)
- `images` (array, required)
- `options` (array, required)
- `currency` (string | null, required)
- `item_code` (string, required)
- `variations` (array, required)
- `price_tiers` (array, required)
- `badges` (array, optional): Badges before the title, e.g. "Buyers' Picks".
- `rating` (number | null, optional)
- `seller` (object, optional)
- `features` (array, optional)
- `shipping` (object | null, optional)
- `max_order` (integer | null, optional)
- `min_order` (integer | null, optional)
- `requested` (string | null, optional)
- `seo_title` (string | null, optional): The name the page gives search engines, which DHgate can rewrite from the title.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `ships_from` (string | null, optional): Country code of the warehouse of the selected variant.
- `description` (string | null, optional)
- `return_days` (number | null, optional)
- `availability` (string | null, optional): e.g. InStock, OutOfStock.
- `deal_ends_at` (string | null, optional): End of the promotion, ISO 8601.
- `review_count` (integer | null, optional)
- `stock_quantity` (integer | null, optional)
- `selected_sku_id` (string | null, optional)
- `discount_percent` (integer | null, optional)

## FAQ

### What does "Get DHgate product" do?

Read one DHgate product from its item code or its URL: title, badges, seller and store, rating and review count, category path, images, description, feature lines and spec attributes, the price and the price before a discount with every quantity tier, the discount and its end, minimum and maximum order, stock and the warehouse it ships from, the variant options (with their pictures) and every variant with its sku id and stock, and the shipping to the browser's country (method, cost, delivery days and dates) and the return days. Prices, stock and shipping are those of the variant DHgate selects, named in selected_sku_id and in each option's selected value. Prices are in the currency the product page shows, given as currency. An item code DHgate does not have is refused with an error that says so.

### How do I automatically get DHgate product on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/get-product

### Is there a dhgate.com API to get DHgate product?

You do not need one. "Get DHgate product" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Optional: url, item_code.

### What does it return?

It returns url, price, title, badges, images, rating, seller, options, currency, features, shipping, item_code, max_order, min_order, requested, seo_title, attributes, breadcrumb, list_price, ships_from, variations, description, price_tiers, return_days, availability, deal_ends_at, review_count, stock_quantity, selected_sku_id, discount_percent.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It only reads. It looks things up on dhgate.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/get-product
