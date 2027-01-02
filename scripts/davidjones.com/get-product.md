# Get David Jones product

Automatically get David Jones product on davidjones.com. Read one product of davidjones.com (Australia, prices in AUD) from its link or its id: brand, name, price, price before the discount and the saving as the page writes it, coupon when the shopper must act to pay less ("BUY 2 FOR $59 EACH", with its terms), every offer of the page, colours and sizes with what is available, pictures, description, the stock or delivery-only line, and the average rating with its review count. zipCode, an Australian postcode, sets the place as the page's Delivery panel does: ships_to names it ("Melbourne VIC 3000, Australia"), delivery is the first delivery option and delivery_options holds them all with their price, for the first size in stock. shipping_price is null when that option depends on an order total ("FREE for orders over $100"). Without zipCode, the page names no place and delivery is its general line, when it shows one. A postcode the site does not know is refused, and a product that is gone fails with cause not_found.

- Site: davidjones.com
- Address: `reduck/davidjones.com/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidjones.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product
```

## Input

- `url` (string, required): The product's link (https://www.davidjones.com/product/...-28888771) or its id (28888771), as Search David Jones products gives them.
- `zipCode` (string, optional): An Australian postcode (3000) to deliver to, as the page's Delivery panel takes it. Without it, the page names no place.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first (the sale price when there is one; the lowest of a range).
- `coupon` (string | null, required): What to do to pay less than price, with its terms, for example "BUY 2 FOR $59 EACH - Buy 2 or more^ selected full priced polos for $59* Each from Rodd & Gunn. Discount applied in the shopping bag. ...". One per line when there are several. Null when there is none: an offer already in the price is in offers alone.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): With zipCode, the first option of the page's Delivery panel, with its price and condition, for example "Standard 2-7 Business Days - FREE - FREE for orders over $100". Without it, the delivery line under the price, for example "Free Standard Delivery on orders over $100*". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, for example "Melbourne VIC 3000, Australia". Null without zipCode: the page then names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page's out-of-stock line, else its line saying the item is only for delivery or only for Click & Collect, else the first delivery option for zipCode. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first delivery option for zipCode, 0 when free. Null when that price depends on an order total ("FREE for orders over $100"), and without zipCode.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes of the selected colour.
- `colour` (string | null, optional): The colour the page shows selected.
- `offers` (array, optional): Every offer the page ties to the product, also those already in the price ("Prices as marked") and bonus gifts.
- `colours` (array, optional)
- `in_stock` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `price_type` (string | null, optional): The site's kind of price, for example ON_DISCOUNT, INTRODUCTORY_OFFER or STANDARD.
- `can_deliver` (boolean | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)
- `delivery_options` (array, optional): Every option of the page's Delivery panel for zipCode, for the first size in stock. Empty without zipCode, for a product not delivered or out of stock, or when the site does not give them.
- `can_click_collect` (boolean | null, optional)

## FAQ

### What does "Get David Jones product" do?

Read one product of davidjones.com (Australia, prices in AUD) from its link or its id: brand, name, price, price before the discount and the saving as the page writes it, coupon when the shopper must act to pay less ("BUY 2 FOR $59 EACH", with its terms), every offer of the page, colours and sizes with what is available, pictures, description, the stock or delivery-only line, and the average rating with its review count. zipCode, an Australian postcode, sets the place as the page's Delivery panel does: ships_to names it ("Melbourne VIC 3000, Australia"), delivery is the first delivery option and delivery_options holds them all with their price, for the first size in stock. shipping_price is null when that option depends on an order total ("FREE for orders over $100"). Without zipCode, the page names no place and delivery is its general line, when it shows one. A postcode the site does not know is refused, and a product that is gone fails with cause not_found.

### How do I automatically get David Jones product on davidjones.com?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product

### Is there a davidjones.com API to get David Jones product?

You do not need one. "Get David Jones product" drives the real davidjones.com pages in a browser, so it works whether or not davidjones.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, badge, brand, price, sizes, colour, coupon, images, offers, rating, colours, currency, delivery, in_stock, ships_to, condition, list_price, price_text, price_type, can_deliver, description, availability, review_count, discount_label, shipping_price, list_price_text, delivery_options, can_click_collect.

### Do I need to be logged in to davidjones.com?

No. It only uses pages of davidjones.com that are reachable without signing in.

### Does it change anything on davidjones.com, or only read data?

It only reads. It looks things up on davidjones.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidjones.com/get-product
