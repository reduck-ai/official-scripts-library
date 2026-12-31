# Get Bunnings Australia product

Automatically get Bunnings Australia product on bunnings.com.au. Read one product of bunnings.com.au from its URL or its item number (I/N), as Search Bunnings Australia products gives them. Returns item_number, url, name, brand, price and currency (AUD), images (every picture of the gallery), rating and review_count, breadcrumb, description, specifications (the page's specification rows), offers (the product's offer labels) and campaign (the promotion the page shows, such as free delivery on tools). coupon is null: Bunnings shows none, and a "Redemption Offer" is a bonus after the purchase. Give zipCode (an Australian postcode) to set it in the page's Delivery picker: ships_to then names the place ("Haymarket NSW 2000"), and delivery, shipping_price and availability are the delivery panel's fee, date and stock line for it. That takes about 30 seconds, up to 50, and those three fields are null when the site does not give its estimate. Without zipCode the page names no place, those four fields are null, and the answer comes in about 5 seconds. Prices are those of the site's default store. A link that opens another product fails with an error that names it.

- Site: bunnings.com.au
- Address: `reduck/bunnings.com.au/get-product`
- Updated: 2026-12-30 (v8)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bunnings.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/get-product
```

## Input

- `url` (string, optional): The product's page on bunnings.com.au, ending in _p followed by its item number.
- `zipCode` (string, optional): An Australian postcode to deliver to, e.g. 2000. Set in the page's Delivery picker: the place it offers first for this postcode is chosen, and delivery, shipping_price, availability and ships_to are those the page shows for it. Leave out to read the page with no delivery place, which is much faster.
- `item_number` (string, optional): The product's item number (I/N), for example 0715241. Give it or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: Bunnings shows no coupon, code or lower price on a condition. A "Redemption Offer" (a bonus product or gift card after the purchase) is in offers, and its terms, when the page gives them, in description.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page shows it (one decimal). Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery panel's fee and date lines for the place of zipCode, as the page writes them. Null without zipCode: the page shows a delivery line only once a postcode is given. Null with ships_to set: the site refused to give its estimate to this run, which does not mean that it does not deliver there.
- `ships_to` (string | null, required): The place the Delivery picker names, e.g. "Haymarket NSW 2000". Null without zipCode: the page then names no place.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price before a discount, struck through beside the price. Null: Bunnings shows no price before a reduction, also for its "New Lowest Prices" offer (in offers).
- `item_number` (string, required)
- `availability` (string | null, required): The delivery panel's stock line ("Available") for the place of zipCode. Null without zipCode: without a place or a store the page shows no stock line. Null too when the site refused its estimate.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The delivery fee the page shows for the place of zipCode, 0 when it says free. Null without zipCode, or when the site refused its estimate.
- `brand` (string | null, optional)
- `offers` (array, optional)
- `campaign` (string | null, optional): The name of the promotion the product is in, as the site names it. Null when none.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (object, optional)

## FAQ

### What does "Get Bunnings Australia product" do?

Read one product of bunnings.com.au from its URL or its item number (I/N), as Search Bunnings Australia products gives them. Returns item_number, url, name, brand, price and currency (AUD), images (every picture of the gallery), rating and review_count, breadcrumb, description, specifications (the page's specification rows), offers (the product's offer labels) and campaign (the promotion the page shows, such as free delivery on tools). coupon is null: Bunnings shows none, and a "Redemption Offer" is a bonus after the purchase. Give zipCode (an Australian postcode) to set it in the page's Delivery picker: ships_to then names the place ("Haymarket NSW 2000"), and delivery, shipping_price and availability are the delivery panel's fee, date and stock line for it. That takes about 30 seconds, up to 50, and those three fields are null when the site does not give its estimate. Without zipCode the page names no place, those four fields are null, and the answer comes in about 5 seconds. Prices are those of the site's default store. A link that opens another product fails with an error that names it.

### How do I automatically get Bunnings Australia product on bunnings.com.au?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/get-product

### Is there a bunnings.com.au API to get Bunnings Australia product?

You do not need one. "Get Bunnings Australia product" drives the real bunnings.com.au pages in a browser, so it works whether or not bunnings.com.au offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, item_number.

### What does it return?

It returns url, name, brand, price, coupon, images, offers, rating, campaign, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, description, item_number, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to bunnings.com.au?

No. It only uses pages of bunnings.com.au that are reachable without signing in.

### Does it change anything on bunnings.com.au, or only read data?

It only reads. It looks things up on bunnings.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bunnings.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bunnings.com.au/get-product
