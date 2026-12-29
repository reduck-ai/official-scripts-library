# Get Amazon.com.au product

Automatically get Amazon.com.au product on amazon.com.au. Get the details of one Amazon.com.au product: price, rating, reviews summary, availability, deal and seller.

- Site: amazon.com.au
- Address: `reduck/amazon.com.au/get-product`
- Updated: 2026-12-28 (v10)
- Author: Reduck AI (reduck)

## About

Use it to check a product's price, stock or deal on Amazon Australia. You also get the brand, feature bullets, description, variants, badges, delivery estimate and return policy. Prices and availability are for an Australian postcode. The product's id in the answer can differ from the one you give when Amazon picks a variant. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com.au/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>.
- `country` (string, optional): A country code for delivery outside Australia. Amazon.com.au's "Deliver to" picker lists New Zealand (NZ) only. zipCode is then not used.
- `zipCode` (string, optional): Australian postcode used to pin the store location (prices, availability).

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): Australian postcode the store was pinned to for this fetch. Empty when country sets a delivery abroad.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, as the page writes it.
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}; id is null for Amazon Retail / when no seller link is shown. Both null when the page shows no seller.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, AUD unless the browser prefers another. Null when the page shows no price.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it in its language, with its condition and without its countdown, for example "FREE delivery Thursday, 17 December". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to Melbourne 3000": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page: its Condition line or the caption of its used or renewed offer ("Refurbished - Excellent", "Used - Very Good"), or a used-only buy box's line. Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when no wayfinding breadcrumb.
- `list_price` (number | null, required): Struck-through list price, in currency, when shown.
- `price_text` (string | null, required): The words of the page for price.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("In stock", "Only 1 left in stock.", "Currently unavailable."), else its first delivery line, as in delivery. Never the words of a button. Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of (Amazon's global ratings). Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, when shown.
- `variant_asins` (array, required): Sibling variant ASINs; empty when the product has no variations.
- `requested_asin` (string, required): ASIN passed in by the caller: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it. 0 when that line says delivery is free with no condition. Null when the page shows no delivery price, or shows one under a condition (a first order, a minimum order, Prime only), or in another currency than price.
- `feature_bullets` (array, required): "About this item" bullets; empty when not rendered (e.g. books).
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.com.au product" do?

Fetch one Amazon.com.au product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, delivery and shipping_price, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition. deal is the deal the page shows: its id, its label as Amazon writes it (for example "Black Friday Deal" or "Limited time deal") and its end time. badges are the other badges next to the title, for example Amazon's Choice. Prices and availability are pinned to an Australian postcode, which zipCode sets; country NZ sets a delivery to New Zealand, the only other country Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.com.au product on amazon.com.au?

Ask an AI agent connected to Reduck to run reduck/amazon.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.au/get-product

### Is there a amazon.com.au API to get Amazon.com.au product?

You do not need one. "Get Amazon.com.au product" drives the real amazon.com.au pages in a browser, so it works whether or not amazon.com.au offers an API for this.

### What information do I need to provide?

Required: asin. Optional: country, zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.com.au?

No. It only uses pages of amazon.com.au that are reachable without signing in.

### Does it change anything on amazon.com.au, or only read data?

It only reads. It looks things up on amazon.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com.au/get-product
