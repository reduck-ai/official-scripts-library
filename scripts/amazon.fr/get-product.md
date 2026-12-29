# Get Amazon.fr product

Automatically get Amazon.fr product on amazon.fr. Get the details of one Amazon.fr product: price, rating, reviews, availability, delivery estimate and seller.

- Site: amazon.fr
- Address: `reduck/amazon.fr/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Give it the product's ASIN, the id in the product link. Use it to follow a price, check a deal or compare products in detail on Amazon.fr. It also returns the product's features, its description and the ids of its other variants. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-product
```

## Input

- `asin` (string, required)
- `country` (string, optional): A country code (DE) for delivery outside France, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional)

## Output

- `url` (string, required): Canonical URL the page declares. Usually /dp/<asin>; some Amazon-brand products declare a /clp/<asin> URL instead.
- `zip` (string, required): French postcode the store was pinned to for this fetch. Empty when country sets a delivery outside France.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal. A deal can apply to one variant only: then only the ASIN of that variant shows it.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books, whose byline names authors instead.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows (e.g. a Kindle title not available for purchase). The price that all shoppers can pay, not the one for Prime members, unless the page has no other offer.
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `byline` (string | null, required): Verbatim byline, e.g. "Visit the Anker Store", "by Author (Author)".
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when the page shows no rating (nobody rated it).
- `seller` (object | null, required): Sold-by seller {name, id}, e.g. {name: "Amazon.fr", id: null}; id is null for Amazon Retail / when no seller link is shown. Both null when the page shows no seller.
- `currency` (string | null, required): ISO 4217 code of price, list_price and shipping_price, EUR unless the browser prefers another.
- `delivery` (string | null, required): The first delivery line of the featured offer, as the page writes it in its language, with its condition, for example "FREE delivery 15 - 17 December on your first order to France, Belgium and Luxembourg.". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for delivery, in its words, for example "Deliver to 75001" or "Deliver to Belgium": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The condition that the buy box states for the offer of price, copied from the page: its Condition line or the caption of its used or renewed offer ("Refurbished - Excellent", "Used - Very Good"), or a used-only buy box's line. Null when the page states no condition, as for a new offer.
- `image_url` (string | null, required): Main product image (high-res when available).
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required): Category path; empty when no wayfinding breadcrumb (e.g. Amazon devices).
- `list_price` (number | null, required): Struck-through list price, in currency, when shown.
- `description` (string | null, required): Product description block, when present.
- `availability` (string | null, required): What the page shows about buying the product now, copied from the page in its language: its stock text ("En stock", "Plus que 3 ex. en stock.", "Actuellement indisponible."), else its first delivery line, as in delivery. Never the words of a button ("Ajouter au panier", "Voir toutes les options d'achat"). Null when the page shows neither.
- `review_count` (integer | null, required): The number of ratings that rating is the average of (Amazon's global ratings). Null when the page shows none.
- `return_policy` (string | null, required): Return policy summary, e.g. "FREE Returns".
- `variant_asins` (array, required): Sibling variant ASINs from the variation widget; empty when the product has no variations.
- `requested_asin` (string, required): ASIN passed in by the caller: the join key.
- `shipping_price` (number | null, required): What delivery adds to price, in currency, for the featured offer, as its first delivery line shows it. 0 when that line says delivery is free with no condition ("FREE delivery Thursday, 10 December.", "Livraison GRATUITE ..."). Null when the page shows no delivery price, or shows one under a condition ("FREE delivery ... on your first order to France, Belgium and Luxembourg", a minimum order), or in another currency than price.
- `feature_bullets` (array, required): "About this item" bullets; empty when not rendered (e.g. books).
- `rating_breakdown` (object | null, required): Percentage of ratings per star bucket, e.g. {"5_star":"73%"}. Null when not rendered.
- `delivery_estimate` (string | null, required): Delivery date/time message, when shown.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Apply 300€ voucher". price never includes it. Null when the page shows none.
- `price_text` (string | null, optional): The words of the page for price.
- `member_price` (number | null, optional): The price that only Prime members pay, in currency. It is equal to price when the page has no offer for other shoppers. Null when the page shows none.
- `member_price_label` (string | null, optional): The words of the page for member_price, for example "Exclusive Prime price". Null when member_price is null.

## FAQ

### What does "Get Amazon.fr product" do?

Fetch a single Amazon.fr product page by ASIN. Returns name, byline, brand, price and its currency, list_price, member_price, member_price_label, shipping_price, delivery, rating, review_count, rating_breakdown, availability, breadcrumb, image_url, feature_bullets, description, attributes, variant_asins, coupon, deal, badges, delivery_estimate, return_policy, and seller. delivery is the first delivery line of the featured offer, as the page writes it, with its condition ("FREE delivery 15 - 17 December on your first order to France, Belgium and Luxembourg."). shipping_price is the amount that line adds to price: 0 when delivery is free with no condition, null when the line shows no price or a price under a condition (a first order, an order minimum). availability is the stock text, else the delivery line, never a button's words. deal is the deal the page shows: its id, its label as Amazon writes it (for example "Offre Pré-Black Friday") and its end time. badges are the other badges next to the title, for example Choix d'Amazon. The returned asin can differ from the requested one when Amazon resolves a variant. For books, brand is null and feature_bullets and attributes are usually empty. Audible audiobook ASINs open Audible's own product page instead, so they fail at once with an error that gives that page's URL. zipCode sets a delivery postcode in France; country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. price is the one that all shoppers can pay.

### How do I automatically get Amazon.fr product on amazon.fr?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-product

### Is there a amazon.fr API to get Amazon.fr product?

You do not need one. "Get Amazon.fr product" drives the real amazon.fr pages in a browser, so it works whether or not amazon.fr offers an API for this.

### What information do I need to provide?

Required: asin. Optional: country, zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, coupon, images, rating, seller, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, price_text, description, availability, member_price, review_count, return_policy, variant_asins, requested_asin, shipping_price, feature_bullets, rating_breakdown, delivery_estimate, member_price_label.

### Do I need to be logged in to amazon.fr?

No. It only uses pages of amazon.fr that are reachable without signing in.

### Does it change anything on amazon.fr, or only read data?

It only reads. It looks things up on amazon.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.fr/get-product
