# Get Amazon product

Automatically get Amazon product on amazon.com. Get the details of one Amazon product: price, rating, reviews, availability, delivery estimate and seller.

- Site: amazon.com
- Address: `reduck/amazon.com/get-product`
- Updated: 2026-12-28 (v34)
- Author: Reduck AI (reduck)

## About

Give it the product's ASIN, the id in the product link. Use it to follow a price, check a deal or compare products in detail. It also returns the product's features, its description and the ids of its other variants. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com/get-product
```

## Input

- `asin` (string, required)
- `country` (string, optional): A country code (FR) for delivery outside the US, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional): A US ZIP code to deliver to. Default 10001.

## Output

- `url` (string, required): The page of the product read: /dp/ followed by its ASIN.
- `zip` (string, required): US ZIP the store was pinned to for this fetch. Empty when country sets a delivery outside the US.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal. A deal can apply to one variant only: then only the ASIN of that variant shows it.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows (e.g. a Kindle title not available for purchase). The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `byline` (string | null, required): Verbatim byline — e.g. "Visit the Anker Store", "by Author (Author)".
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}, e.g. {name: "Amazon.com", id: null}; id is null for Amazon Retail / when no seller link is shown. Both null when the page shows no seller.
- `options` (array, required): The variation picker of the page: each dimension (for example Size, Color, Style) in the page order, named in the language of the page. Empty when the product has no variations.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, as the store shows them. Null when the page shows no price.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it in its language, with its condition, for example "$3.99 delivery Thursday, December 17." or "FREE delivery Saturday, December 12 on orders shipped by Amazon over $25". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to New York 10001" or "Deliver to France": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page: its Condition line or the caption of its used or renewed offer ("Refurbished - Excellent", "Used - Very Good"), or a used-only buy box's line ("Used: Very Good"). Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): The spec rows of the page: the product overview table, else the Product information table, else the rows of the "About this item" block (clothing). Empty when the page shows none.
- `breadcrumb` (array, required): Category path; empty when no wayfinding breadcrumb (e.g. Amazon devices).
- `list_price` (number | null, required): Struck-through list price, in currency, when shown.
- `price_text` (string | null, required): The words of the page for price.
- `variations` (array, required): Every variant of the product, each with its value for each dimension of options. Empty when the product has no variations.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("In Stock", "Only 2 left in stock - order soon.", "Currently unavailable."), else its first delivery line, as in delivery. Never the words of a button ("Add to cart", "See All Buying Options"). Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of (Amazon's global ratings). Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, e.g. "FREE Returns".
- `variant_asins` (array, required): The ASINs of every variant, as in variations. Empty when the product has no variations.
- `requested_asin` (string, required): ASIN passed in by the caller — the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it ("$3.99 delivery" is 3.99). 0 when that line says delivery is free with no condition. Null when the page shows no delivery price, or shows one under a condition ("FREE delivery ... on orders shipped by Amazon over $25", a first order, Prime only), or in another currency than price.
- `feature_bullets` (array, required): The "About this item" bullets. Empty when the page has none (for example books).
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon product" do?

Fetch a single Amazon product page by ASIN. Returns name, byline, brand, price and its currency, list_price, member_price, member_price_label, shipping_price, delivery, rating, review_count, rating_breakdown, availability, breadcrumb, image_url, feature_bullets, description, attributes, variant_asins, coupon, deal, badges, delivery_estimate, return_policy, and seller. delivery is the first delivery line of the featured offer, as the page writes it, with its condition ("$3.99 delivery Thursday, December 17."). shipping_price is the amount that line adds to price: 0 when delivery is free with no condition, null when the line shows no price or a price under a condition (an order minimum, Prime). availability is the stock text, else the delivery line, never a button's words. deal is the deal the page shows: its id, its label as Amazon writes it (for example "Limited time deal" or "Black Friday Deal") and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant. For books, brand is null and feature_bullets and attributes are usually empty. Audible audiobook ASINs open Audible's own product page instead, so they fail at once with an error that gives that page's URL. zipCode sets a delivery ZIP code in the US; country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon product on amazon.com?

Ask an AI agent connected to Reduck to run reduck/amazon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com/get-product

### Is there a amazon.com API to get Amazon product?

You do not need one. "Get Amazon product" drives the real amazon.com pages in a browser, so it works whether or not amazon.com offers an API for this.

### What information do I need to provide?

Required: asin. Optional: country, zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, options, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, variations, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.com?

No. It only uses pages of amazon.com that are reachable without signing in.

### Does it change anything on amazon.com, or only read data?

It only reads. It looks things up on amazon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com/get-product
