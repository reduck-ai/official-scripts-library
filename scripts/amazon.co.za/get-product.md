# Get Amazon.co.za product

Automatically get Amazon.co.za product on amazon.co.za. Fetch one Amazon.co.za (South Africa) product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, delivery and shipping_price, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. availability is the stock text, else the delivery line, never a button's words. Amazon.co.za takes no postcode and no country from a signed-out visitor, so zip is empty and delivery is for the location Amazon infers from the browser; ships_to is that place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

- Site: amazon.co.za
- Address: `reduck/amazon.co.za/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>, or asin from Search Amazon.co.za products.

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): Empty: amazon.co.za takes no postcode from a signed-out visitor.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal of this item. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges other than the deal, for example Amazon's Choice. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, as the page writes it.
- `images` (array, required): Every picture of the gallery, main first.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when nobody rated it.
- `seller` (object | null, required): Sold-by seller {name, id} of the featured offer; id is null for Amazon.co.za itself or when no seller link is shown.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, ZAR unless the browser prefers another. Null when the page shows no price.
- `delivery` (string | null, required): The featured offer's first delivery line, as the page writes it, with its condition and without its countdown. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Delivering to Johannesburg 2196": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition the buy box states for the offer of price ("Refurbished - Excellent", "Used - Very Good"). Null for a new offer.
- `image_url` (string | null, required): Main product image.
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when none.
- `list_price` (number | null, required): The crossed-out price of the same offer as price, in currency. Null when the page shows none.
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

### What does "Get Amazon.co.za product" do?

Fetch one Amazon.co.za (South Africa) product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, delivery and shipping_price, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. availability is the stock text, else the delivery line, never a button's words. Amazon.co.za takes no postcode and no country from a signed-out visitor, so zip is empty and delivery is for the location Amazon infers from the browser; ships_to is that place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.co.za product on amazon.co.za?

Ask an AI agent connected to Reduck to run reduck/amazon.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/get-product

### Is there a amazon.co.za API to get Amazon.co.za product?

You do not need one. "Get Amazon.co.za product" drives the real amazon.co.za pages in a browser, so it works whether or not amazon.co.za offers an API for this.

### What information do I need to provide?

Required: asin.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.co.za?

No. It only uses pages of amazon.co.za that are reachable without signing in.

### Does it change anything on amazon.co.za, or only read data?

It only reads. It looks things up on amazon.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.za/get-product
