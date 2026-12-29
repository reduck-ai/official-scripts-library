# Get AmericanTrucks product

Automatically get AmericanTrucks product on americantrucks.com. Read one product page of americantrucks.com from its URL: name, brand, price and its currency, the price before a discount, the coupon the page offers, stock, delivery line and its price, pictures, rating and review count, the reviews on the page, features, description, attributes, part numbers, open box price, and each variant with its own price, coupon and stock. When the shopper must choose a variant first, price is the lowest one, price_max the highest, and delivery is null. The coupon is not taken off price: when only some variants have one, it names their option. delivery and shipping_price are for the postal code in ships_to: zipCode sets it, else the site picks it from the browser's address. shipping_price is 0 when delivery is free, and null when the page gives no amount. A page that does not exist, or a link that opens another product, fails with an error that says so.

- Site: americantrucks.com
- Address: `reduck/americantrucks.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americantrucks.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/get-product
```

## Input

- `url` (string, required): The product page's URL, as Search AmericanTrucks products gives it, or its last part (kn-series-57-fipk-cai-0408-54l).
- `zipCode` (string, optional): A US postal code to deliver to, for example 10001. The site also takes a Canadian one. Without it, the site picks one from the browser's address.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `unit` (string | null, optional): What the price is for, for example each, kit or set of 4.
- `badge` (string | null, optional): The label above the price, for example Sale.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay without the coupon. The lowest one when it depends on a variant to choose.
- `coupon` (string | null, optional): The coupon the page offers to tick: what it saves and its condition. It is not in price. When only some variants have one, each is given after its option, one per line. Null when the page offers none.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when no one rated it.
- `reviews` (array, optional): The reviews on the page, up to 10.
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional): The postal code the page delivers to.
- `variants` (array, optional): The variants to choose from. Empty when there is only one.
- `warranty` (string | null, optional)
- `condition` (string | null, optional): Open Box when the product is sold only as such. Null when the page states none.
- `price_max` (number | null, optional): The end of the price range the page shows. Null when the page shows one price.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `description` (string | null, optional)
- `freight_fee` (number | null, optional)
- `availability` (string | null, optional)
- `part_numbers` (array, optional)
- `review_count` (integer | null, optional): The number of reviews. The page writes 500+ above 500.
- `open_box_price` (number | null, optional): The lowest price of an open box one, when the page offers it.
- `shipping_price` (number | null, optional)
- `rating_breakdown` (object | null, optional)
- `whats_in_the_box` (array, optional)
- `installation_time` (string | null, optional)

## FAQ

### What does "Get AmericanTrucks product" do?

Read one product page of americantrucks.com from its URL: name, brand, price and its currency, the price before a discount, the coupon the page offers, stock, delivery line and its price, pictures, rating and review count, the reviews on the page, features, description, attributes, part numbers, open box price, and each variant with its own price, coupon and stock. When the shopper must choose a variant first, price is the lowest one, price_max the highest, and delivery is null. The coupon is not taken off price: when only some variants have one, it names their option. delivery and shipping_price are for the postal code in ships_to: zipCode sets it, else the site picks it from the browser's address. shipping_price is 0 when delivery is free, and null when the page gives no amount. A page that does not exist, or a link that opens another product, fails with an error that says so.

### How do I automatically get AmericanTrucks product on americantrucks.com?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/get-product

### Is there a americantrucks.com API to get AmericanTrucks product?

You do not need one. "Get AmericanTrucks product" drives the real americantrucks.com pages in a browser, so it works whether or not americantrucks.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns sku, url, name, unit, badge, brand, price, coupon, images, rating, reviews, category, currency, delivery, features, in_stock, ships_to, variants, warranty, condition, price_max, attributes, breadcrumb, list_price, description, freight_fee, availability, part_numbers, review_count, open_box_price, shipping_price, rating_breakdown, whats_in_the_box, installation_time.

### Do I need to be logged in to americantrucks.com?

No. It only uses pages of americantrucks.com that are reachable without signing in.

### Does it change anything on americantrucks.com, or only read data?

It only reads. It looks things up on americantrucks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americantrucks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americantrucks.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americantrucks.com/get-product
