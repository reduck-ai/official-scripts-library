# Get Decofurn product

Automatically get Decofurn product on decofurnsa.co.za. Read one product page of Decofurn (decofurnsa.co.za), the South African furniture and decor store, from its URL. Returns name, price in rand, list_price before the reduction, discount label, online stock or delivery line, pictures, rating with its breakdown, review count, the first reviews the page shows, description, specifications, and every option (colour, size) with its own price, stock and link. A product with options is read with the option the page selects: the one of the link when it is in stock, else the first in stock; selected_variant says which one was read. delivery is the page's delivery line: free above an order amount, else worked out at checkout, so shipping_price is null. The site delivers in South Africa only and lets a visitor choose no delivery place, so the script takes no postcode or country, and ships_to is null. The stock of the physical stores is not returned. A product that does not exist fails with a not_found error.

- Site: decofurnsa.co.za
- Address: `reduck/decofurnsa.co.za/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decofurnsa.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/get-product
```

## Input

- `url` (string, required): The url of a product from search-products or list_deals, or the url of a variant from an earlier call.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): Null: Decofurn's product pages show no coupon or promo code.
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5. Null when no one rated it.
- `reviews` (array, optional): The first reviews, as the page shows them.
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean, optional): Whether the variant read can be bought online.
- `ships_to` (string | null, optional): Null: the site has one delivery promise for South Africa.
- `variants` (array, optional): Empty for a product without options.
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's sold out label, else its delivery line.
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): Null: delivery is free above an order amount, else worked out at checkout.
- `specifications` (array, optional)
- `rating_breakdown` (object | null, optional)
- `selected_variant` (string | null, optional): Null for a product without options.

## FAQ

### What does "Get Decofurn product" do?

Read one product page of Decofurn (decofurnsa.co.za), the South African furniture and decor store, from its URL. Returns name, price in rand, list_price before the reduction, discount label, online stock or delivery line, pictures, rating with its breakdown, review count, the first reviews the page shows, description, specifications, and every option (colour, size) with its own price, stock and link. A product with options is read with the option the page selects: the one of the link when it is in stock, else the first in stock; selected_variant says which one was read. delivery is the page's delivery line: free above an order amount, else worked out at checkout, so shipping_price is null. The site delivers in South Africa only and lets a visitor choose no delivery place, so the script takes no postcode or country, and ships_to is null. The stock of the physical stores is not returned. A product that does not exist fails with a not_found error.

### How do I automatically get Decofurn product on decofurnsa.co.za?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/get-product

### Is there a decofurnsa.co.za API to get Decofurn product?

You do not need one. "Get Decofurn product" drives the real decofurnsa.co.za pages in a browser, so it works whether or not decofurnsa.co.za offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, price, coupon, images, rating, reviews, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, product_type, review_count, discount_label, shipping_price, specifications, rating_breakdown, selected_variant.

### Do I need to be logged in to decofurnsa.co.za?

No. It only uses pages of decofurnsa.co.za that are reachable without signing in.

### Does it change anything on decofurnsa.co.za, or only read data?

It only reads. It looks things up on decofurnsa.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decofurnsa.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decofurnsa.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decofurnsa.co.za/get-product
