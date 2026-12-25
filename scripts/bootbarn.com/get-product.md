# Get Boot Barn product

Automatically get Boot Barn product on bootbarn.com. Read one bootbarn.com (US) product page, from its URL or its item number: name, brand, item number and style number, price in US dollars, the original price and the discount label when it is marked down, badges (for example Special Offer: FREE SHIPPING), stock line ("In Stock, Ships Today"), the ship-to-address delivery line ("Arrives in 3-6 business days"), shipping price (0 when the page offers free shipping, otherwise null), pictures of the gallery, colors and sizes with whether each size can be selected, and the average rating and review count of its reviews. The delivery promise is one for the United States: Boot Barn takes no postcode for it, so ships_to is null. A link to a product that no longer exists fails with a not found error.

- Site: bootbarn.com
- Address: `reduck/bootbarn.com/get-product`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bootbarn.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product
```

## Input

- `id` (string, optional): The item number (id of search-products), when no url is given.
- `url` (string, optional): A bootbarn.com product link, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (null, optional)
- `condition` (null, optional)
- `list_price` (number | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Boot Barn product" do?

Read one bootbarn.com (US) product page, from its URL or its item number: name, brand, item number and style number, price in US dollars, the original price and the discount label when it is marked down, badges (for example Special Offer: FREE SHIPPING), stock line ("In Stock, Ships Today"), the ship-to-address delivery line ("Arrives in 3-6 business days"), shipping price (0 when the page offers free shipping, otherwise null), pictures of the gallery, colors and sizes with whether each size can be selected, and the average rating and review count of its reviews. The delivery promise is one for the United States: Boot Barn takes no postcode for it, so ships_to is null. A link to a product that no longer exists fails with a not found error.

### How do I automatically get Boot Barn product on bootbarn.com?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product

### Is there a bootbarn.com API to get Boot Barn product?

You do not need one. "Get Boot Barn product" drives the real bootbarn.com pages in a browser, so it works whether or not bootbarn.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpn, url, name, brand, color, price, sizes, badges, colors, images, rating, currency, delivery, discount, ships_to, condition, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to bootbarn.com?

No. It only uses pages of bootbarn.com that are reachable without signing in.

### Does it change anything on bootbarn.com, or only read data?

It only reads. It looks things up on bootbarn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bootbarn.com/get-product
