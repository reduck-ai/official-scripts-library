# Get Amazon.in product

Automatically get Amazon.in product on amazon.in. Get one Amazon.in product: title, price, rating, availability, features, seller and delivery estimate.

- Site: amazon.in
- Address: `reduck/amazon.in/get-product`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product's details before you buy or compare. You also get the list price, the deal and badges the page shows, the return policy and the other variants. Amazon can answer with a variant of the product you asked for. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.in/get-product
```

## Input

- `asin` (string, required)
- `zipCode` (string, optional)

## Output

- `url` (string, required): Canonical URL the page declares. Usually /dp/<asin>.
- `zip` (string, required): Indian PIN code the store was pinned to for this fetch.
- `asin` (string | null, required): ASIN actually displayed (differs from requested when Amazon resolves a variant).
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal.
- `name` (string | null, required)
- `brand` (string | null, required): Brand parsed from the byline. Null for books.
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows (e.g. a Kindle title not available for purchase).
- `badges` (array, required): Badges next to the title, other than the deal.
- `byline` (string | null, required): Verbatim byline.
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `rating` (number | null, required): Average stars out of 5.
- `seller` (object | null, required): Sold-by seller {name, id}; id is null when no seller link is shown.
- `currency` (string | null, required): ISO 4217 code of price and list_price, as the store shows them. Null when the page shows no price.
- `image_url` (string | null, required)
- `attributes` (object, required): Product-overview spec table; empty when not rendered.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through list price, in currency, when shown.
- `price_text` (string | null, required): The featured-offer price as the page writes it.
- `description` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `return_policy` (string | null, required)
- `variant_asins` (array, required)
- `requested_asin` (string, required): ASIN passed in by the caller.
- `feature_bullets` (array, required)
- `rating_breakdown` (object | null, required)
- `delivery_estimate` (string | null, required)

## FAQ

### What does "Get Amazon.in product" do?

Fetch a single Amazon.in product page by ASIN. Returns name, byline, brand, price and its currency, list_price, rating, review_count, rating_breakdown, availability, breadcrumb, image_url, feature_bullets, description, attributes, variant_asins, deal, badges, delivery_estimate, return_policy, and seller. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant. For books, brand is null and feature_bullets and attributes are usually empty.

### How do I automatically get Amazon.in product on amazon.in?

Ask an AI agent connected to Reduck to run reduck/amazon.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.in/get-product

### Is there a amazon.in API to get Amazon.in product?

You do not need one. "Get Amazon.in product" drives the real amazon.in pages in a browser, so it works whether or not amazon.in offers an API for this.

### What information do I need to provide?

Required: asin. Optional: zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, images, rating, seller, currency, image_url, attributes, breadcrumb, list_price, price_text, description, availability, review_count, return_policy, variant_asins, requested_asin, feature_bullets, rating_breakdown, delivery_estimate.

### Do I need to be logged in to amazon.in?

No. It only uses pages of amazon.in that are reachable without signing in.

### Does it change anything on amazon.in, or only read data?

It only reads. It looks things up on amazon.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.in/get-product
