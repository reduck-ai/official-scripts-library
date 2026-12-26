# Get Foot Locker product

Automatically get Foot Locker product on footlocker.com. Get a Foot Locker US product with its price in US dollars, rating, and every size and color with stock.

- Site: footlocker.com
- Address: `reduck/footlocker.com/get-product`
- Updated: 2026-12-25 (v9)
- Author: Reduck AI (reduck)

## About

Use it to check sizes and stock on footlocker.com. Give it the product id or link. An id that Foot Locker does not have gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.com/get-product
```

## Input

- `product` (string, required): Product id (the code at the end of a product link, for example D1391100) or a footlocker.com product link, of one color or of a model.
- `zipCode` (string, optional): A US zip code to ship to (Puerto Rico's too, for example 00901), as the page's zip picker takes it. Without it, the page's default zip.

## Output

- `id` (string, required): Product id (SKU) of the color shown.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price now, in USD.
- `sizes` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody reviewed the product.
- `currency` (string, required)
- `delivery` (string | null, required): The delivery line of the page, in its words, for example Free standard delivery.
- `ships_to` (string | null, required): The zip code the page ships to.
- `variants` (array, required): Each color and size of the model.
- `condition` (null, required): Always null: the page shows no condition.
- `availability` (null, required): Always null: until a size is chosen, the page draws no stock line and no delivery date. Stock per size is in sizes. Never a button's words.
- `review_count` (integer | null, required): The count of reviews that rating averages. Null when nobody reviewed the product.
- `shipping_price` (number | null, required): 0 when the page says standard delivery is free. Null when it shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `genders` (array, optional)
- `on_sale` (boolean | null, optional)
- `model_id` (string | null, optional)
- `available` (boolean | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `launch_date` (string | null, optional)
- `available_to_ship` (boolean | null, optional)

## FAQ

### What does "Get Foot Locker product" do?

Get one Foot Locker (footlocker.com, US) product by its id or link: name, brand, color, price and list price in USD, stock, rating, description, its sizes with stock and price, and every color and size variant of the model. An id that Foot Locker does not have gives an error that says so.

### How do I automatically get Foot Locker product on footlocker.com?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/get-product

### Is there a footlocker.com API to get Foot Locker product?

You do not need one. "Get Foot Locker product" drives the real footlocker.com pages in a browser, so it works whether or not footlocker.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, images, rating, genders, on_sale, currency, delivery, model_id, ships_to, variants, available, condition, categories, list_price, description, launch_date, availability, review_count, shipping_price, available_to_ship.

### Do I need to be logged in to footlocker.com?

No. It only uses pages of footlocker.com that are reachable without signing in.

### Does it change anything on footlocker.com, or only read data?

It only reads. It looks things up on footlocker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.com/get-product
