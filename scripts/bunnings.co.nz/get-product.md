# Get Bunnings New Zealand product

Automatically get Bunnings New Zealand product on bunnings.co.nz. Read one product of bunnings.co.nz from its URL or its item number (I/N), as Search Bunnings New Zealand products gives them. Returns item_number, url, name, brand, seller (for a Marketplace item), price and currency (NZD), images (every picture of the gallery), rating and review_count, options (the other sizes or colours, each with its own item number), breadcrumb, features, description, specifications, offers (the product's labels) and campaign (the promotion the page shows, such as free delivery on tools). list_price and coupon are null: Bunnings shows no price before a discount and no coupon, and a "Redemption Offer" is a bonus product with a purchase, whose terms are in description. Give zipCode (a New Zealand postcode) to set it in the page's Delivery picker: ships_to then names the place ("Auckland 1010"), and delivery, shipping_price and availability are the delivery panel's fee, date and stock line for it. Without zipCode the page names no place: ships_to and delivery are null, and availability only says when an item is sold in store only. Prices are those of the site's default store. A link that opens another product, an item that does not exist and a postcode the picker does not know each fail with an error that says so.

- Site: bunnings.co.nz
- Address: `reduck/bunnings.co.nz/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bunnings.co.nz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/get-product
```

## Input

- `url` (string, optional): The product's page on bunnings.co.nz, ending in _p followed by its item number. Give it or item_number.
- `zipCode` (string, optional): A New Zealand postcode to deliver to, e.g. 1010. Set in the page's Delivery picker: the first place it offers for this postcode is chosen, and delivery, shipping_price, availability and ships_to are those the page shows for it. Leave out to read the page with no delivery place.
- `item_number` (string, optional): The product's item number (I/N), for example 0715241. Give it or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the page shows no coupon, code or lower price on a condition. A "Redemption Offer" (a bonus product with a purchase) is in offers, and its terms, when the page gives them, in description.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page shows it (one decimal). Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery panel's fee and date lines for the place of zipCode, as the page writes them. Null without zipCode.
- `ships_to` (string | null, required): The place the Delivery picker names, e.g. "Auckland 1010". Null without zipCode.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price before a discount, struck through beside the price. Null: the page shows one price only.
- `item_number` (string, required)
- `availability` (string | null, required): With zipCode, the delivery panel's stock line ("Available", "Low stock"). "In-store only" when the page says the item is not sold online. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The delivery fee the page shows for the place of zipCode, 0 when it says free or included. Without zipCode, 0 when the page says delivery is included in the price, else null.
- `brand` (string | null, optional)
- `offers` (array, optional)
- `seller` (string | null, optional): The Marketplace seller that sells and delivers the item. Null when Bunnings sells it.
- `options` (array, optional): The versions of the product the page offers (sizes, colours), the selected one included. Empty when there is only one.
- `campaign` (string | null, optional): The name of the promotion the product is in, as the site names it. Null when none.
- `features` (array, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (object, optional)

## FAQ

### What does "Get Bunnings New Zealand product" do?

Read one product of bunnings.co.nz from its URL or its item number (I/N), as Search Bunnings New Zealand products gives them. Returns item_number, url, name, brand, seller (for a Marketplace item), price and currency (NZD), images (every picture of the gallery), rating and review_count, options (the other sizes or colours, each with its own item number), breadcrumb, features, description, specifications, offers (the product's labels) and campaign (the promotion the page shows, such as free delivery on tools). list_price and coupon are null: Bunnings shows no price before a discount and no coupon, and a "Redemption Offer" is a bonus product with a purchase, whose terms are in description. Give zipCode (a New Zealand postcode) to set it in the page's Delivery picker: ships_to then names the place ("Auckland 1010"), and delivery, shipping_price and availability are the delivery panel's fee, date and stock line for it. Without zipCode the page names no place: ships_to and delivery are null, and availability only says when an item is sold in store only. Prices are those of the site's default store. A link that opens another product, an item that does not exist and a postcode the picker does not know each fail with an error that says so.

### How do I automatically get Bunnings New Zealand product on bunnings.co.nz?

Ask an AI agent connected to Reduck to run reduck/bunnings.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/get-product

### Is there a bunnings.co.nz API to get Bunnings New Zealand product?

You do not need one. "Get Bunnings New Zealand product" drives the real bunnings.co.nz pages in a browser, so it works whether or not bunnings.co.nz offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, item_number.

### What does it return?

It returns url, name, brand, price, coupon, images, offers, rating, seller, options, campaign, currency, delivery, features, ships_to, condition, breadcrumb, list_price, price_text, description, item_number, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to bunnings.co.nz?

No. It only uses pages of bunnings.co.nz that are reachable without signing in.

### Does it change anything on bunnings.co.nz, or only read data?

It only reads. It looks things up on bunnings.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bunnings.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bunnings.co.nz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bunnings.co.nz/get-product
