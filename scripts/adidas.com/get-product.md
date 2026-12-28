# Get adidas product

Automatically get adidas product on adidas.com. Get one product of the adidas US store (adidas.com/us) by its article number or product link, with an optional US ZIP code to deliver to: name, brand line, category, color, gender, sports, price and original price in US dollars, the promotion notes shown under the price and the coupon they offer (null when none), description and highlights, breadcrumbs, badges, rating, review count, images, the delivery line and the place it names, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

- Site: adidas.com
- Address: `reduck/adidas.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adidas.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adidas.com/get-product
```

## Input

- `product` (string, required): adidas article number (for example B75807, the product_id of Search adidas products) or an adidas.com/us product link.
- `zipCode` (string, optional): US ZIP code to deliver to (12345 or 12345-1234), as the product page's delivery picker takes it. Without it, the place adidas picks (10001).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Current price.
- `sizes` (array, required)
- `coupon` (string | null, required): The offer the page's promotion callouts make to pay less than the price, in their words. Null when the page shows none, as when its only callout says the item is excluded from promotions.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, in its words. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for its delivery, in its words, for example Delivery to 60614. Null when the page shows no delivery block.
- `condition` (string | null, required): Null: adidas states no condition. It sells new items.
- `product_id` (string, required)
- `availability` (string | null, required): The delivery line the page shows, in its words. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price. Its free delivery depends on the size and color, or on a Prime or adiClub membership.
- `color_variations` (array, required)
- `brand` (string | null, optional): adidas brand line, for example Originals or Performance.
- `color` (string | null, optional)
- `badges` (array, optional)
- `gender` (string | null, optional): adidas gender code: M, W, U (unisex) or K (kids).
- `sports` (array, optional)
- `callouts` (array, optional): The promotion notes the page shows under the price, in its words, for example This item is excluded from most promotions.
- `category` (string | null, optional)
- `subtitle` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): Original price when the product is on sale, else null.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `model_number` (string | null, optional)
- `discount_percent` (number | null, optional)
- `max_order_quantity` (integer | null, optional)
- `availability_status` (string | null, optional): Stock status of the product as adidas gives it, for example IN_STOCK.
- `recommendation_percent` (number | null, optional)

## FAQ

### What does "Get adidas product" do?

Get one product of the adidas US store (adidas.com/us) by its article number or product link, with an optional US ZIP code to deliver to: name, brand line, category, color, gender, sports, price and original price in US dollars, the promotion notes shown under the price and the coupon they offer (null when none), description and highlights, breadcrumbs, badges, rating, review count, images, the delivery line and the place it names, the stock status, each size with its SKU, GTIN, stock status and stock count, and the other colors with their prices. The stock fields are null when adidas did not load the stock of the product. An unknown article number is refused with an error.

### How do I automatically get adidas product on adidas.com?

Ask an AI agent connected to Reduck to run reduck/adidas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.com/get-product

### Is there a adidas.com API to get adidas product?

You do not need one. "Get adidas product" drives the real adidas.com pages in a browser, so it works whether or not adidas.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, sizes, badges, coupon, gender, images, rating, sports, callouts, category, currency, delivery, ships_to, subtitle, condition, highlights, list_price, product_id, breadcrumbs, description, availability, model_number, review_count, shipping_price, color_variations, discount_percent, max_order_quantity, availability_status, recommendation_percent.

### Do I need to be logged in to adidas.com?

No. It only uses pages of adidas.com that are reachable without signing in.

### Does it change anything on adidas.com, or only read data?

It only reads. It looks things up on adidas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adidas.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adidas.com/get-product
