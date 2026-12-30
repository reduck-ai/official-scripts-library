# Get Boot Barn product

Automatically get Boot Barn product on bootbarn.com. Read one bootbarn.com (US) product page, from its URL or its item number: name, brand, item number and style number, price, the original price and the discount label when it is marked down, the promotions of the page and the coupon to earn (for example "2 for $88"), badges, stock or delivery line, shipping price (0 when the page offers free shipping, otherwise null), pictures of the gallery, colors and sizes with whether each size can be selected, and the average rating and review count. Pass country to see the product as delivered to another country: the price then comes in the currency Boot Barn uses for it, and ships_to names the country. Boot Barn takes no postcode for delivery. A country it does not deliver to, or a product that no longer exists, fails with an error that says so.

- Site: bootbarn.com
- Address: `reduck/bootbarn.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bootbarn.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product
```

## Input

- `id` (string, optional): The item number (id of search-products), when no url is given.
- `url` (string, optional): A bootbarn.com product link, as search-products returns it.
- `country` (string, optional): Country code to deliver to (CA, GB, NL). The price then comes in the currency Boot Barn uses for it. Default: the United States.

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
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (null, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Boot Barn product" do?

Read one bootbarn.com (US) product page, from its URL or its item number: name, brand, item number and style number, price, the original price and the discount label when it is marked down, the promotions of the page and the coupon to earn (for example "2 for $88"), badges, stock or delivery line, shipping price (0 when the page offers free shipping, otherwise null), pictures of the gallery, colors and sizes with whether each size can be selected, and the average rating and review count. Pass country to see the product as delivered to another country: the price then comes in the currency Boot Barn uses for it, and ships_to names the country. Boot Barn takes no postcode for delivery. A country it does not deliver to, or a product that no longer exists, fails with an error that says so.

### How do I automatically get Boot Barn product on bootbarn.com?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product

### Is there a bootbarn.com API to get Boot Barn product?

You do not need one. "Get Boot Barn product" drives the real bootbarn.com pages in a browser, so it works whether or not bootbarn.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, mpn, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, currency, delivery, discount, ships_to, condition, list_price, promotions, availability, review_count, shipping_price.

### Do I need to be logged in to bootbarn.com?

No. It only uses pages of bootbarn.com that are reachable without signing in.

### Does it change anything on bootbarn.com, or only read data?

It only reads. It looks things up on bootbarn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bootbarn.com/get-product
