# Get Famous Footwear product

Automatically get Famous Footwear product on famousfootwear.com. Read one product page of famousfootwear.com (US), for the color its URL names: name, brand, color, gender, price and the price before a discount with the savings, the sale, final-sale and promo-code-excluded flags, pictures of the gallery, rating and review count, every size with its width and whether it is in stock, the other colors with their URL, badges, description, and the page's shipping lines (availability is the shipping option's line, such as "Ship to Address is available"; delivery the line under it, such as "Receive in 3-5 business days with standard shipping."; shipping_note the members' offer under it). Some brands only show their price in the cart: price is then null and price_in_cart true. shipping_price is null, as the page gives free shipping only to signed-in members; ships_to is null, as the site ships across the US at one promise. A link to a product that is gone, or that the site sends to another product, is refused.

- Site: famousfootwear.com
- Address: `reduck/famousfootwear.com/get-product`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/famousfootwear.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/get-product
```

## Input

- `url` (string, required): The product's URL, e.g. https://www.famousfootwear.com/product/nike-mens-air-max-ltd-3-sneaker-1054683/black-white-grey-45264, as Search Famous Footwear products gives it, or its id (the part after /product/).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `gender` (string | null, optional)
- `on_sale` (boolean, optional)
- `savings` (string | null, optional)
- `in_stock` (boolean, optional)
- `final_sale` (boolean, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `item_number` (string | null, optional)
- `price_in_cart` (boolean, optional)
- `shipping_note` (string | null, optional)
- `promo_code_excluded` (boolean, optional)

## FAQ

### What does "Get Famous Footwear product" do?

Read one product page of famousfootwear.com (US), for the color its URL names: name, brand, color, gender, price and the price before a discount with the savings, the sale, final-sale and promo-code-excluded flags, pictures of the gallery, rating and review count, every size with its width and whether it is in stock, the other colors with their URL, badges, description, and the page's shipping lines (availability is the shipping option's line, such as "Ship to Address is available"; delivery the line under it, such as "Receive in 3-5 business days with standard shipping."; shipping_note the members' offer under it). Some brands only show their price in the cart: price is then null and price_in_cart true. shipping_price is null, as the page gives free shipping only to signed-in members; ships_to is null, as the site ships across the US at one promise. A link to a product that is gone, or that the site sends to another product, is refused.

### How do I automatically get Famous Footwear product on famousfootwear.com?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/get-product

### Is there a famousfootwear.com API to get Famous Footwear product?

You do not need one. "Get Famous Footwear product" drives the real famousfootwear.com pages in a browser, so it works whether or not famousfootwear.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, gender, images, rating, on_sale, savings, currency, delivery, in_stock, ships_to, condition, final_sale, list_price, description, item_number, availability, review_count, price_in_cart, shipping_note, shipping_price, promo_code_excluded.

### Do I need to be logged in to famousfootwear.com?

No. It only uses pages of famousfootwear.com that are reachable without signing in.

### Does it change anything on famousfootwear.com, or only read data?

It only reads. It looks things up on famousfootwear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/famousfootwear.com/get-product
