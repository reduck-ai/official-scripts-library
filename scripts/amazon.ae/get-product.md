# Get Amazon.ae product

Automatically get Amazon.ae product on amazon.ae. Fetch one Amazon.ae (United Arab Emirates) product page by ASIN or by its link: name, byline, brand, price and its currency, list price, member_price, member_price_label, shipping price, delivery, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, options and variations, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the first delivery line of the featured offer, as the page writes it; shipping_price is what that line adds to price (0 when free with no condition, null under a condition). availability is the stock text, else the delivery line. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. Prices are in UAE dirhams unless the browser prefers another currency; delivery is for the store's default location (Dubai) unless country sets a delivery to another country that Amazon's "Deliver to" list offers (BH, KW, OM, QA, SA). ships_to is the delivery place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

- Site: amazon.ae
- Address: `reduck/amazon.ae/get-product`
- Updated: 2026-12-29 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.ae/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.ae/get-product
```

## Input

- `url` (string, optional): The product's link on amazon.ae, as search-products returns it (/dp/<ASIN>). Used when asin is not given.
- `asin` (string, optional): 10-character Amazon ASIN, as in /dp/<ASIN>. Give it, or url.
- `country` (string, optional): A country code for delivery outside the UAE, from the countries Amazon's "Deliver to" picker lists (BH, KW, OM, QA, SA).

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): Empty: amazon.ae has no postcode, it delivers by city, and the store keeps its default location (Dubai). Empty when country sets a delivery abroad.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows. The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal.
- `byline` (string | null, required): Verbatim byline, for example "Visit the Anker Store".
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}; id is null for Amazon itself or when no seller link is shown.
- `options` (array, required): The variation picker of the page: each dimension (Size, Color, Style) in the page order. Empty when the product has no variations.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, as the store shows them: AED unless the browser prefers another. Null when the page shows no price.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it in its language, with its condition, for example "FREE delivery Tomorrow, 15 December". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to Saudi Arabia": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page ("Renewed", "Used - Very Good"). Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): The spec rows of the page. Empty when the page shows none.
- `breadcrumb` (array, required): Category path; empty when the page shows none.
- `list_price` (number | null, required): The crossed-out price of the same offer as price, in currency. Null when the page shows none.
- `price_text` (string | null, required): The words of the page for price.
- `variations` (array, required): Every variant of the product, each with its value for each dimension of options.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("In Stock", "Only 2 left in stock - order soon.", "Currently unavailable."), else its first delivery line. Never the words of a button. Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of. Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, e.g. "FREE Returns".
- `variant_asins` (array, required)
- `requested_asin` (string, required): ASIN asked for, from asin or url: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it. 0 when that line says delivery is free with no condition. Null when the page shows no delivery price, or one under a condition (a first order, an order minimum, Prime only), or in another currency than price.
- `feature_bullets` (array, required): The "About this item" bullets. Empty when the page has none.
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.ae product" do?

Fetch one Amazon.ae (United Arab Emirates) product page by ASIN or by its link: name, byline, brand, price and its currency, list price, member_price, member_price_label, shipping price, delivery, rating, review count, rating breakdown, availability, condition, breadcrumb, images, feature bullets, description, attributes, options and variations, coupon, deal, badges, delivery estimate, return policy and seller. delivery is the first delivery line of the featured offer, as the page writes it; shipping_price is what that line adds to price (0 when free with no condition, null under a condition). availability is the stock text, else the delivery line. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. Prices are in UAE dirhams unless the browser prefers another currency; delivery is for the store's default location (Dubai) unless country sets a delivery to another country that Amazon's "Deliver to" list offers (BH, KW, OM, QA, SA). ships_to is the delivery place as the page names it. The returned asin can differ from the requested one when Amazon resolves a variant. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.ae product on amazon.ae?

Ask an AI agent connected to Reduck to run reduck/amazon.ae/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ae/get-product

### Is there a amazon.ae API to get Amazon.ae product?

You do not need one. "Get Amazon.ae product" drives the real amazon.ae pages in a browser, so it works whether or not amazon.ae offers an API for this.

### What information do I need to provide?

Optional: url, asin, country.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, options, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, variations, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.ae?

No. It only uses pages of amazon.ae that are reachable without signing in.

### Does it change anything on amazon.ae, or only read data?

It only reads. It looks things up on amazon.ae and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.ae/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ae/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.ae/get-product
