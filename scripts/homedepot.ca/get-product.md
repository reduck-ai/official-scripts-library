# Get a Home Depot Canada product

Automatically get a Home Depot Canada product on homedepot.ca. Read one homedepot.ca product from its SKU or its product link, optionally for a Canadian delivery postal code: name, brand, model number, price and the price before a discount in CAD for the shopper's store, pictures, rating, review count, the reviews its page shows, description, bullet features, specifications, variant options, online and store stock, delivery line, delivery time and the postal code it ships to. An unknown SKU is refused with a clear message. Home Depot delivers only in Canada.

- Site: homedepot.ca
- Address: `reduck/homedepot.ca/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/get-product
```

## Input

- `product` (string, required): The product's SKU (10 digits, the id of search-products) or its homedepot.ca product link.
- `zipCode` (string, optional): A Canadian postal code to deliver to, such as V6B 1A1. Without it, the postal code the site picks for this browser.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The postal code the page names for delivery, for example V6B 1A1.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `unit` (string | null, optional): What the price is for, for example each.
- `brand` (string | null, optional)
- `store` (string | null, optional): The store whose price and stock are read.
- `reviews` (array, optional)
- `savings` (number | null, optional)
- `features` (array, optional)
- `variants` (array, optional)
- `promotion` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `model_number` (string | null, optional)
- `delivery_time` (string | null, optional): The delivery time the site gives, for example 3 – 9 Days.
- `percent_saving` (string | null, optional)
- `specifications` (array, optional)
- `pickup_in_store` (boolean | null, optional)
- `store_stock_level` (integer | null, optional)
- `online_stock_level` (integer | null, optional)
- `store_stock_status` (string | null, optional)
- `online_stock_status` (string | null, optional)

## FAQ

### What does "Get a Home Depot Canada product" do?

Read one homedepot.ca product from its SKU or its product link, optionally for a Canadian delivery postal code: name, brand, model number, price and the price before a discount in CAD for the shopper's store, pictures, rating, review count, the reviews its page shows, description, bullet features, specifications, variant options, online and store stock, delivery line, delivery time and the postal code it ships to. An unknown SKU is refused with a clear message. Home Depot delivers only in Canada.

### How do I automatically get a Home Depot Canada product on homedepot.ca?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/get-product

### Is there a homedepot.ca API to get a Home Depot Canada product?

You do not need one. "Get a Home Depot Canada product" drives the real homedepot.ca pages in a browser, so it works whether or not homedepot.ca offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, unit, brand, price, store, images, rating, reviews, savings, currency, delivery, features, ships_to, variants, condition, promotion, list_price, price_text, breadcrumbs, description, availability, model_number, review_count, delivery_time, percent_saving, shipping_price, specifications, pickup_in_store, store_stock_level, online_stock_level, store_stock_status, online_stock_status.

### Do I need to be logged in to homedepot.ca?

No. It only uses pages of homedepot.ca that are reachable without signing in.

### Does it change anything on homedepot.ca, or only read data?

It only reads. It looks things up on homedepot.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.ca/get-product
