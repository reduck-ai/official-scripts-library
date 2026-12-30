# Get Bob Shop product

Automatically get Bob Shop product on bobshop.co.za. Fetch one product page of Bob Shop (bobshop.co.za), the South African marketplace, by its URL or its Bob Shop ID. Returns name, price in rand, list_price (the indicative market price), discount label, stock line, condition, pictures, courier delivery line and its price, collection and handling lines, returns, seller with its rating score, customer rating, breadcrumb, attributes, description, and the options and variants with their own price and stock. Bob Shop sells at a fixed price (Buy now) and by auction: for an auction, price is the current or starting bid, and buy_now_price is the price to buy it at once, when the seller gives one; discount_label is then about the buy-now price. When a product has variants, price and availability are those of the variant the page selects, named in selected_variant; pass a variant's own url to read another one. shipping_price is the courier price the page shows for most areas of South Africa; some areas pay a surcharge, which the site works out only for a signed-in account. It is null when free shipping depends on an order amount. A product that has ended is still returned, with status CLOSED. A product that does not exist fails with a not_found error.

- Site: bobshop.co.za
- Address: `reduck/bobshop.co.za/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bobshop.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/get-product
```

## Input

- `product` (string, required): The product's URL on bobshop.co.za (a variant's URL too), or its Bob Shop ID, for example 708098574.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price the page shows. For an auction, the current or starting bid.
- `coupon` (string | null, required): Null: a product page shows no coupon. The site takes promo codes at checkout only.
- `images` (array, required)
- `rating` (number | null, required): The average of the customer ratings of this product, out of 5, as the page shows it. Null when nobody rated it.
- `status` (string | null, required): OPEN, LOADED (not open yet) or CLOSED.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required)
- `list_price` (number | null, required): The indicative market price, when the page shows one.
- `sale_format` (string, required): Buy now or Auction.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `seller` (object, optional)
- `ends_at` (string | null, optional)
- `options` (array, optional)
- `returns` (array, optional)
- `variants` (array, optional)
- `attributes` (object, optional)
- `bids_label` (string | null, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `buy_now_price` (number | null, optional): The price to buy it at once. Null for an auction without one.
- `discount_label` (string | null, optional)
- `delivery_details` (string | null, optional)
- `selected_variant` (string | null, optional): The id of the variant that price and availability are for. Null when the product has none, or the page selects none.
- `shipping_options` (array, optional): Every line of the page's Shipping block, collection and handling time included.

## FAQ

### What does "Get Bob Shop product" do?

Fetch one product page of Bob Shop (bobshop.co.za), the South African marketplace, by its URL or its Bob Shop ID. Returns name, price in rand, list_price (the indicative market price), discount label, stock line, condition, pictures, courier delivery line and its price, collection and handling lines, returns, seller with its rating score, customer rating, breadcrumb, attributes, description, and the options and variants with their own price and stock. Bob Shop sells at a fixed price (Buy now) and by auction: for an auction, price is the current or starting bid, and buy_now_price is the price to buy it at once, when the seller gives one; discount_label is then about the buy-now price. When a product has variants, price and availability are those of the variant the page selects, named in selected_variant; pass a variant's own url to read another one. shipping_price is the courier price the page shows for most areas of South Africa; some areas pay a surcharge, which the site works out only for a signed-in account. It is null when free shipping depends on an order amount. A product that has ended is still returned, with status CLOSED. A product that does not exist fails with a not_found error.

### How do I automatically get Bob Shop product on bobshop.co.za?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/get-product

### Is there a bobshop.co.za API to get Bob Shop product?

You do not need one. "Get Bob Shop product" drives the real bobshop.co.za pages in a browser, so it works whether or not bobshop.co.za offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, price, coupon, images, rating, seller, status, ends_at, options, returns, currency, delivery, ships_to, variants, condition, attributes, bids_label, breadcrumb, list_price, description, sale_format, availability, review_count, buy_now_price, discount_label, shipping_price, delivery_details, selected_variant, shipping_options.

### Do I need to be logged in to bobshop.co.za?

No. It only uses pages of bobshop.co.za that are reachable without signing in.

### Does it change anything on bobshop.co.za, or only read data?

It only reads. It looks things up on bobshop.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bobshop.co.za/get-product
