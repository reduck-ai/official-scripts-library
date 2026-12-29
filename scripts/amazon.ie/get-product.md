# Get Amazon.ie product

Automatically get Amazon.ie product on amazon.ie. Fetch one Amazon.ie (Ireland) product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, delivery and shipping_price, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. availability is the stock text, else the delivery line, never a button's words. Pinned to a Dublin Eircode unless zipCode gives another. ships_to is the delivery place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

- Site: amazon.ie
- Address: `reduck/amazon.ie/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.ie/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.ie/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>, or asin from Search Amazon.ie products.
- `zipCode` (string, optional): An Irish Eircode to deliver to. Default D02 X285.

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): The Irish postcode the store was pinned to (D02 X285, Dublin).
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal of this item. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges other than the deal, for example Amazon's Choice. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, as the page writes it.
- `images` (array, required): Every picture of the gallery, main first.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when nobody rated it.
- `seller` (object | null, required): Sold-by seller {name, id} of the featured offer; id is null for Amazon.ie itself or when no seller link is shown.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, EUR unless the browser prefers another. Null when the page shows no price.
- `delivery` (string | null, required): The featured offer's first delivery line, as the page writes it, with its condition and without its countdown. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to T12": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition the buy box states for the offer of price ("Refurbished - Excellent", "Used - Very Good"). Null for a new offer.
- `image_url` (string | null, required): Main product image.
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when none.
- `list_price` (number | null, required): Struck-through list price, in currency, when shown.
- `price_text` (string | null, required): The words of the page for price.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, in its words: its stock text, else its first delivery line. Never a button's words. Null when it shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of. Null when none is shown.
- `return_policy` (string | null, required): Return policy summary, when shown.
- `variant_asins` (array, required): Sibling variant ASINs; empty without variations.
- `requested_asin` (string, required): ASIN passed in by the caller: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, as the delivery line shows it. 0 when free with no condition. Null when delivery is null, or under a condition (a first order, a minimum order), or in another currency.
- `feature_bullets` (array, required): "About this item" bullets; empty when none.
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.ie product" do?

Fetch one Amazon.ie (Ireland) product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, delivery and shipping_price, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. availability is the stock text, else the delivery line, never a button's words. Pinned to a Dublin Eircode unless zipCode gives another. ships_to is the delivery place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.ie product on amazon.ie?

Ask an AI agent connected to Reduck to run reduck/amazon.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ie/get-product

### Is there a amazon.ie API to get Amazon.ie product?

You do not need one. "Get Amazon.ie product" drives the real amazon.ie pages in a browser, so it works whether or not amazon.ie offers an API for this.

### What information do I need to provide?

Required: asin. Optional: zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.ie?

No. It only uses pages of amazon.ie that are reachable without signing in.

### Does it change anything on amazon.ie, or only read data?

It only reads. It looks things up on amazon.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ie/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.ie/get-product
