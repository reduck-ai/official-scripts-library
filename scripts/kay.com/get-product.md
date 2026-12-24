# Get Kay Jewelers product

Automatically get Kay Jewelers product on kay.com. One product of kay.com (Kay Jewelers, US store, prices in USD), from its URL or its item id (V-580555201 or 580555201): name, price, price before discount and discount, pictures, specials such as Holiday Deal, rating and review count, the sizes or other options with their price and stock status, metal and stone details, description and item number. A link that Kay sends to another product page returns that page's product, with its own id. An id that Kay does not know fails with a user error.

- Site: kay.com
- Address: `reduck/kay.com/get-product`
- Updated: 2026-12-19 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kay.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kay.com/get-product
```

## Input

- `product` (string, required): The product's URL on kay.com, or its item id (the id of Search Kay Jewelers products, such as V-580555201).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `metal` (string | null, optional)
- `price` (number | null, optional)
- `stone` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `specials` (array, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `item_number` (string | null, optional)
- `metal_color` (string | null, optional)
- `purchasable` (boolean | null, optional)
- `stone_shape` (string | null, optional)
- `availability` (string | null, optional): Null: the product page shows no stock or delivery line before a size is chosen.
- `jewelry_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): The stock status in the site's data, such as inStock or outOfStock.
- `price_ends_at` (string | null, optional)
- `shipping_price` (number | null, optional)
- `discount_percent` (number | null, optional)
- `diamond_total_weight` (string | null, optional)

## FAQ

### What does "Get Kay Jewelers product" do?

One product of kay.com (Kay Jewelers, US store, prices in USD), from its URL or its item id (V-580555201 or 580555201): name, price, price before discount and discount, pictures, specials such as Holiday Deal, rating and review count, the sizes or other options with their price and stock status, metal and stone details, description and item number. A link that Kay sends to another product page returns that page's product, with its own id. An id that Kay does not know fails with a user error.

### How do I automatically get Kay Jewelers product on kay.com?

Ask an AI agent connected to Reduck to run reduck/kay.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/get-product

### Is there a kay.com API to get Kay Jewelers product?

You do not need one. "Get Kay Jewelers product" drives the real kay.com pages in a browser, so it works whether or not kay.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, metal, price, stone, images, rating, options, currency, delivery, specials, condition, list_price, breadcrumbs, description, item_number, metal_color, purchasable, stone_shape, availability, jewelry_type, review_count, stock_status, price_ends_at, shipping_price, discount_percent, diamond_total_weight.

### Do I need to be logged in to kay.com?

No. It only uses pages of kay.com that are reachable without signing in.

### Does it change anything on kay.com, or only read data?

It only reads. It looks things up on kay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kay.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kay.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kay.com/get-product
