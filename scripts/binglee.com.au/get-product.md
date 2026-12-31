# Get Bing Lee product

Automatically get Bing Lee product on binglee.com.au. Read one product of Bing Lee (binglee.com.au, Australia) from its link, its id or its model number: name, brand, price in Australian dollars, the struck-through ticket price and when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, the stock line, the pictures of its gallery, key features, description, specifications, rating, review count and the first 8 reviews. The delivery options, with their prices and dates, are those of an Australian postcode (Sydney 2000 when none is given), and ships_to names the suburb. A product that is out of stock has no delivery option. A link or an id the shop does not have fails with a not-found error.

- Site: binglee.com.au
- Address: `reduck/binglee.com.au/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/binglee.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/get-product
```

## Input

- `id` (string, optional): The product's id, or its model number as the page writes it (447626-01), instead of url.
- `url` (string, optional): The product's link on binglee.com.au (https://www.binglee.com.au/products/...), as Search Bing Lee products returns it.
- `zipCode` (string, optional): An Australian postcode for the delivery, set as the shop's postcode box does, with the first suburb it suggests. Sydney 2000 when omitted.

## Output

- `id` (string, required): The product's id: Get Bing Lee product takes it.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the shop's words: a bundle to buy, a cashback to claim. Several are separated by a semicolon.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, one decimal. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option for the place, with its price and dates. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for its delivery.
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The struck-through ticket price. Null when none is shown.
- `availability` (string | null, required): The stock line of the page, such as "IN STOCK - LOW STOCK" or "OUT OF STOCK".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first delivery option for the place.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional): The labels on the picture, such as Clearance or Bundle Offer.
- `colour` (string | null, optional)
- `offers` (array, optional): Every promotion and mention the shop attaches to the product, in its words: bundles, gifts, warranties, awards.
- `reviews` (array | null, optional): The first 8 reviews, most relevant first, as the page shows them. Null when they did not load.
- `category` (string | null, optional)
- `sold_out` (boolean, optional)
- `highlights` (array, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional): "Hot Price" when the shop writes it beside the price.
- `deal_ends_at` (string | null, optional): When the reduced price ends, ISO 8601.
- `specifications` (array, optional)
- `delivery_options` (array, optional): Every delivery option for the place, in the page's order. Empty for a product that is out of stock, or when the shop does not deliver it there.

## FAQ

### What does "Get Bing Lee product" do?

Read one product of Bing Lee (binglee.com.au, Australia) from its link, its id or its model number: name, brand, price in Australian dollars, the struck-through ticket price and when the reduced price ends, the coupon (a bundle to buy or a cashback to claim, in the shop's words), every promotion, the stock line, the pictures of its gallery, key features, description, specifications, rating, review count and the first 8 reviews. The delivery options, with their prices and dates, are those of an Australian postcode (Sydney 2000 when none is given), and ships_to names the suburb. A product that is out of stock has no delivery option. A link or an id the shop does not have fails with a not-found error.

### How do I automatically get Bing Lee product on binglee.com.au?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/get-product

### Is there a binglee.com.au API to get Bing Lee product?

You do not need one. "Get Bing Lee product" drives the real binglee.com.au pages in a browser, so it works whether or not binglee.com.au offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, model, price, badges, colour, coupon, images, offers, rating, reviews, category, currency, delivery, ships_to, sold_out, condition, highlights, list_price, description, price_label, availability, deal_ends_at, review_count, shipping_price, specifications, delivery_options.

### Do I need to be logged in to binglee.com.au?

No. It only uses pages of binglee.com.au that are reachable without signing in.

### Does it change anything on binglee.com.au, or only read data?

It only reads. It looks things up on binglee.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/binglee.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/binglee.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/binglee.com.au/get-product
