# Get Alo Yoga product

Automatically get Alo Yoga product on aloyoga.com. Read one product of Alo Yoga (aloyoga.com, US activewear brand) from its URL or its handle (the last part of the URL). Returns its name with the colour, price and price before a discount, currency, pictures, badge, rating, review count, review summary and first reviews, description, fit and fabric details, every size with its price and stock ("Only 3 Left!", "Sold Out Online"), the other colours with their prices, the shipping options and the return policy. Each colour of a style is its own product. size reads the stock line and the same-day delivery of one size. zipCode (US) adds same-day delivery when the store offers it there for that size, or for the first size in stock. country gives the price and delivery terms for another country. A product that does not exist, or is not sold in that country, fails with cause "not_found".

- Site: aloyoga.com
- Address: `reduck/aloyoga.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aloyoga.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/get-product
```

## Input

- `url` (string, required): The product's URL, or its handle, for example w5766r-7-8-high-waist-airlift-legging-black.
- `size` (string, optional): A size of the product as variants names it, for example M. Without it, no size is selected, as when the page opens.
- `country` (string, optional): A country code (FR) for delivery to another country, from the store's "Ship To" list. Default: the country of the URL, else US.
- `zipCode` (string, optional): A US ZIP code, for the delivery options there. Not used with another country.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): The name followed by the colour.
- `price` (number | null, required): The price of the selected size, else the one the page shows first.
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option the store lists for the place: its name, time and price. For another country, the store's shipping line with its condition. Null for a product with no shipping (an e-gift card).
- `ships_to` (string | null, required): The country the store names, with the ZIP code when one is given.
- `condition` (string | null, required)
- `list_price` (number | null, required)
- `availability` (string | null, required): The stock line of the selected size ("Only 3 Left!"), or "Sold Out Online" when it or every size is sold out, else the first delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when that option is free. Null when free shipping depends on an order minimum.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional)
- `handle` (string, optional)
- `details` (object, optional): The store's detail blocks by their name: fit, fabrication, materials, care.
- `reviews` (array, optional): The first reviews of the page (10 at most), best rated first, as the page sorts them.
- `in_stock` (boolean, optional): True when the selected size, or at least one size when none is selected, can be bought.
- `tax_note` (string | null, optional): What the store says about taxes and duties beside the price for that country. Null for the United States.
- `variants` (array, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `return_policy` (string | null, optional)
- `selected_size` (string | null, optional)
- `review_summary` (string | null, optional): The store's own summary of the reviews.
- `shipping_options` (array, optional)

## FAQ

### What does "Get Alo Yoga product" do?

Read one product of Alo Yoga (aloyoga.com, US activewear brand) from its URL or its handle (the last part of the URL). Returns its name with the colour, price and price before a discount, currency, pictures, badge, rating, review count, review summary and first reviews, description, fit and fabric details, every size with its price and stock ("Only 3 Left!", "Sold Out Online"), the other colours with their prices, the shipping options and the return policy. Each colour of a style is its own product. size reads the stock line and the same-day delivery of one size. zipCode (US) adds same-day delivery when the store offers it there for that size, or for the first size in stock. country gives the price and delivery terms for another country. A product that does not exist, or is not sold in that country, fails with cause "not_found".

### How do I automatically get Alo Yoga product on aloyoga.com?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/get-product

### Is there a aloyoga.com API to get Alo Yoga product?

You do not need one. "Get Alo Yoga product" drives the real aloyoga.com pages in a browser, so it works whether or not aloyoga.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: size, country, zipCode.

### What does it return?

It returns id, url, name, badge, brand, color, price, colors, coupon, handle, images, rating, details, reviews, currency, delivery, in_stock, ships_to, tax_note, variants, condition, list_price, description, availability, product_type, review_count, return_policy, selected_size, review_summary, shipping_price, shipping_options.

### Do I need to be logged in to aloyoga.com?

No. It only uses pages of aloyoga.com that are reachable without signing in.

### Does it change anything on aloyoga.com, or only read data?

It only reads. It looks things up on aloyoga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aloyoga.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aloyoga.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aloyoga.com/get-product
