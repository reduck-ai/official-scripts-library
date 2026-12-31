# Get CarParts.com product

Automatically get CarParts.com product on carparts.com. Fetch one CarParts.com product by its link: name, brand, price, price before a discount, refundable core charge, pictures, stock, delivery line and dates, free shipping, specifications, description, rating and the three latest reviews. zipCode is a US ZIP code that delivery is read for; without it, the store places the shopper from their address. A product that does not exist, or that the store sends to another product, is refused with an error that says so. The store delivers in the US only.

- Site: carparts.com
- Address: `reduck/carparts.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carparts.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carparts.com/get-product
```

## Input

- `url` (string, required): The product's link, as search-products gives it, for example https://www.carparts.com/details/brake-pad-set/a-premium/prmapbpd172.
- `zipCode` (string, optional): A five-digit US ZIP code: delivery is read for that place.

## Output

- `id` (string, required)
- `mpn` (string | null, required)
- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `part` (string | null, required): The kind of part, for example Brake Pad Set.
- `brand` (string | null, required)
- `price` (number | null, required): Without core_charge, as the page shows it.
- `coupon` (null, required): Null: the store shows no coupon on a product.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `reviews` (array, required): The three latest reviews, as the page shows first. The store also counts reviews of similar parts.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example Get it Saturday, Jan 2, Standard Delivery. Null when out of stock or when the store gives no date.
- `ships_to` (string | null, required): The delivery place, for example New York, 10001.
- `condition` (string | null, required)
- `attributes` (object, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price. Null when there is none, as for a product out of stock.
- `core_charge` (number | null, required): A deposit paid on top of price, given back when the old part is returned. Null when there is none.
- `description` (string | null, required)
- `availability` (string | null, required): Out of Stock, else the delivery line.
- `review_count` (integer | null, required)
- `discount_label` (string | null, required): The saving as the page writes it, for example Save $4.51 (4%).
- `shipping_price` (number | null, required): 0 for a product with free shipping. Null when shipping is paid: the store shows its price at checkout only.
- `member_shipping` (string | null, required): Set when shipping is free for paying CarParts+ Gold members only.
- `delivery_options` (array, required)

## FAQ

### What does "Get CarParts.com product" do?

Fetch one CarParts.com product by its link: name, brand, price, price before a discount, refundable core charge, pictures, stock, delivery line and dates, free shipping, specifications, description, rating and the three latest reviews. zipCode is a US ZIP code that delivery is read for; without it, the store places the shopper from their address. A product that does not exist, or that the store sends to another product, is refused with an error that says so. The store delivers in the US only.

### How do I automatically get CarParts.com product on carparts.com?

Ask an AI agent connected to Reduck to run reduck/carparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/get-product

### Is there a carparts.com API to get CarParts.com product?

You do not need one. "Get CarParts.com product" drives the real carparts.com pages in a browser, so it works whether or not carparts.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, mpn, sku, url, name, part, brand, price, coupon, images, rating, reviews, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, core_charge, description, availability, review_count, discount_label, shipping_price, member_shipping, delivery_options.

### Do I need to be logged in to carparts.com?

No. It only uses pages of carparts.com that are reachable without signing in.

### Does it change anything on carparts.com, or only read data?

It only reads. It looks things up on carparts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carparts.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carparts.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carparts.com/get-product
