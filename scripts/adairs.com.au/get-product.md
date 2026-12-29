# Get Adairs product

Automatically get Adairs product on adairs.com.au. Read one product of Adairs (adairs.com.au, Australia) from its page link, as Search Adairs products returns it: name, product code, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line, badge, gallery pictures, rating, the reviews the page shows (up to 100, most recent first), what is included, product details and care notes, category path and the links to its other styles. variants lists every size with its own prices and stock line; the page selects none, so price and availability are those of the first size it lists. availability is the page's stock line ("Out of stock for delivery", "Low stock online"), else its delivery line. delivery is the page's delivery line with its conditions; shipping_price is null, as the shop only states a minimum order for free delivery. zipCode, an Australian postcode, sets the delivery suburb as the shop's own box does; ships_to then names it, and is null without it. A product that is gone fails with cause not_found, a postcode the shop does not know with cause bad_place.

- Site: adairs.com.au
- Address: `reduck/adairs.com.au/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adairs.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/get-product
```

## Input

- `url` (string, required): The product's page on adairs.com.au, for example https://www.adairs.com.au/bedroom/sheets/adairs/worlds-softest-cotton-white-sheet-set/
- `zipCode` (string, optional): Australian postcode to deliver to, for example 3000.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay for the first size the page lists.
- `coupon` (string | null, required): The lower price a Linen Lovers member pays for the first size, as the page writes it, with what the page says membership costs ("Linen Lovers $106.87. … $19.95 for a two year membership.") and its Linen Lovers offers. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The delivery suburb the page names.
- `variants` (array, required)
- `condition` (string | null, required): Null: the shop sells new products and states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives no delivery price, only the minimum order for free delivery.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `deals` (array, optional)
- `details` (array, optional)
- `reviews` (array | null, optional): Null when the reviews could not be read.
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `member_price` (number | null, optional)
- `other_styles` (array, optional)
- `recommendation` (string | null, optional)
- `whats_included` (string | null, optional)

## FAQ

### What does "Get Adairs product" do?

Read one product of Adairs (adairs.com.au, Australia) from its page link, as Search Adairs products returns it: name, product code, brand, price in Australian dollars and the struck-through price before the discount, the Linen Lovers member price, the offer line, badge, gallery pictures, rating, the reviews the page shows (up to 100, most recent first), what is included, product details and care notes, category path and the links to its other styles. variants lists every size with its own prices and stock line; the page selects none, so price and availability are those of the first size it lists. availability is the page's stock line ("Out of stock for delivery", "Low stock online"), else its delivery line. delivery is the page's delivery line with its conditions; shipping_price is null, as the shop only states a minimum order for free delivery. zipCode, an Australian postcode, sets the delivery suburb as the shop's own box does; ships_to then names it, and is null without it. A product that is gone fails with cause not_found, a postcode the shop does not know with cause bad_place.

### How do I automatically get Adairs product on adairs.com.au?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/get-product

### Is there a adairs.com.au API to get Adairs product?

You do not need one. "Get Adairs product" drives the real adairs.com.au pages in a browser, so it works whether or not adairs.com.au offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, badge, brand, deals, price, coupon, images, rating, details, reviews, currency, delivery, ships_to, variants, condition, categories, list_price, availability, member_price, other_styles, review_count, recommendation, shipping_price, whats_included.

### Do I need to be logged in to adairs.com.au?

No. It only uses pages of adairs.com.au that are reachable without signing in.

### Does it change anything on adairs.com.au, or only read data?

It only reads. It looks things up on adairs.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adairs.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adairs.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adairs.com.au/get-product
