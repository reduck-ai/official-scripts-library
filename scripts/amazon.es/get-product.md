# Get Amazon.es product

Automatically get Amazon.es product on amazon.es. Get the details of one Amazon.es product: price, rating, availability, deal and delivery estimate.

- Site: amazon.es
- Address: `reduck/amazon.es/get-product`
- Updated: 2026-12-29 (v14)
- Author: Reduck AI (reduck)

## About

Use it to check a product on Amazon Spain before you buy or to follow its price. Give it the product's id. You get the title, brand, price, rating, availability, features, variants, seller and return policy. Amazon can return a different variant than the one you asked for. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>.
- `country` (string, optional): A country code (FR) for delivery outside Spain, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional): Spanish postcode used to pin the store location.

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): Spanish postcode the store was pinned to for this fetch. Empty when country sets a delivery outside Spain.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, e.g. "Visita la tienda de Anker".
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}; id is null for Amazon Retail / when no seller link is shown. Both null when the page shows no seller.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, EUR unless the browser prefers another. Null when the page shows no price.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it in its language, with its condition and without its countdown, for example "FREE delivery Thursday, 17 December on your first order." on a page in English. Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to 28001" or "Deliver to France": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page: its Condition line or the caption of its used or renewed offer ("Refurbished - Excellent", "Used - Very Good"), or a used-only buy box's line. Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when no wayfinding breadcrumb.
- `list_price` (number | null, required): The crossed-out price of the same offer as price, in currency. Null when the page shows none.
- `price_text` (string | null, required): The words of the page for price.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("En stock", "In stock", "No disponible."), else its first delivery line, as in delivery. Never the words of a button. Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of (Amazon's global ratings). Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, when shown.
- `variant_asins` (array, required): Sibling variant ASINs; empty when the product has no variations.
- `requested_asin` (string, required): ASIN passed in by the caller: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it. 0 when that line says delivery is free with no condition. Null when the page shows no delivery price, or shows one under a condition (a first order, a minimum basket, Prime only), or in another currency than price.
- `feature_bullets` (array, required): "About this item" bullets; empty when not rendered (e.g. books).
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.es product" do?

Fetch one Amazon.es product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, shipping_price, delivery, rating, review count, rating breakdown, availability, breadcrumb, image, feature bullets, description, attributes, variants, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the featured offer's first delivery line as the page writes it, with its condition; shipping_price is what that line adds to the price: 0 when free with no condition, null under a condition (a first order) or with no price. availability is the stock text, else the delivery line, never a button's words. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant. zipCode sets a delivery postcode in Spain; country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.es product on amazon.es?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-product

### Is there a amazon.es API to get Amazon.es product?

You do not need one. "Get Amazon.es product" drives the real amazon.es pages in a browser, so it works whether or not amazon.es offers an API for this.

### What information do I need to provide?

Required: asin. Optional: country, zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.es?

No. It only uses pages of amazon.es that are reachable without signing in.

### Does it change anything on amazon.es, or only read data?

It only reads. It looks things up on amazon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.es/get-product
