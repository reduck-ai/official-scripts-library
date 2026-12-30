# Get Amazon.co.uk product

Automatically get Amazon.co.uk product on amazon.co.uk. Get the full details of one Amazon.co.uk product: price, rating, deal, delivery and seller.

- Site: amazon.co.uk
- Address: `reduck/amazon.co.uk/get-product`
- Updated: 2026-12-29 (v16)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy or to watch its price. You get the title, brand, price, list price, rating and its breakdown, availability, features, description, attributes, variants, deal, badges, delivery estimate, return policy and seller. Give the product's id; Amazon can answer with a different variant's id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>.
- `country` (string, optional): A country code (IE) for delivery outside the United Kingdom, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional): UK postcode used to pin the store location.

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): UK postcode the store was pinned to for this fetch. Empty when country sets a delivery outside the United Kingdom.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, e.g. "Visit the Anker Store", "by Author (Author)".
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}; id is null for Amazon Retail / when no seller link is shown. Both null when the page shows no seller.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, as the page shows them: GBP, the store's own currency, which the script sets whatever the browser's country. Null when the page shows no price.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it, with its condition and without its countdown, for example "FREE delivery Friday, 18 December on your first order to UK or Ireland.". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to London SW1A 1AA" or "Deliver to Ireland": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page: its Condition line or the caption of its used or renewed offer ("Refurbished - Premium", "Used - Very Good"), or a used-only buy box's line. Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when no wayfinding breadcrumb.
- `list_price` (number | null, required): The crossed-out price of the same offer as price, in currency. Null when the page shows none.
- `price_text` (string | null, required): The words of the page for price.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("In stock", "Only 3 left in stock.", "Currently unavailable."), else its first delivery line. Never the words of a button. Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of (Amazon's global ratings). Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, e.g. "FREE Returns".
- `variant_asins` (array, required): Sibling variant ASINs; empty when the product has no variations.
- `requested_asin` (string, required): ASIN passed in by the caller: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it. 0 when that line says delivery is free with no condition ("FREE delivery Tuesday, 15 December"). Null when the page shows no delivery price, or shows one under a condition ("FREE delivery ... on your first order", a minimum order), or in another currency than price.
- `feature_bullets` (array, required): "About this item" bullets; empty when not rendered (e.g. books).
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.co.uk product" do?

Fetch one Amazon.co.uk product page by ASIN: name, byline, brand, price and its currency, list price, member_price, member_price_label, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, variants, coupon, deal, badges, delivery line and shipping price, delivery estimate, return policy and seller. Prices are in pounds (GBP), as a UK shopper sees them, whatever the country of the browser: the script sets the store's currency and a UK postcode (zipCode gives another). country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. deal is the deal the page shows: its id, its label as Amazon writes it (for example "Early Black Friday" or "Ends in" before a countdown) and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.co.uk product on amazon.co.uk?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get-product

### Is there a amazon.co.uk API to get Amazon.co.uk product?

You do not need one. "Get Amazon.co.uk product" drives the real amazon.co.uk pages in a browser, so it works whether or not amazon.co.uk offers an API for this.

### What information do I need to provide?

Required: asin. Optional: country, zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.co.uk?

No. It only uses pages of amazon.co.uk that are reachable without signing in.

### Does it change anything on amazon.co.uk, or only read data?

It only reads. It looks things up on amazon.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.uk/get-product
