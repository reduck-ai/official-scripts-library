# Get Amazon.es product

Automatically get Amazon.es product on amazon.es. Get the details of one Amazon.es product: price, rating, availability, deal and delivery estimate.

- Site: amazon.es
- Address: `reduck/amazon.es/get-product`
- Updated: 2026-12-05 (v7)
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
- `zipCode` (string, optional): Spanish postcode used to pin the store location.

## Output

- `url` (string, required)
- `zip` (string, required)
- `asin` (string | null, required)
- `deal` (object | null, required): The deal that the page shows for this product. Null when there is no deal. A deal can apply to one variant only: then only the ASIN of that variant shows it.
- `name` (string | null, required)
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows (e.g. a Kindle title not available for purchase).
- `badges` (array, required): Badges next to the title, other than the deal. Empty when there are none.
- `images` (array, required): Every picture of the page's gallery at its largest size, main picture first. The main picture alone when the page has no gallery.
- `seller` (object | null, required)
- `currency` (string | null, required): ISO 4217 code of price and list_price, as the store shows them. Null when the page shows no price.
- `price_text` (string | null, required): The featured-offer price as the page writes it.
- `variant_asins` (array, required)
- `requested_asin` (string, required)
- `brand` (string | null, optional)
- `byline` (string | null, optional)
- `rating` (number | null, optional)
- `image_url` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through list price, in currency, when shown.
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `return_policy` (string | null, optional)
- `feature_bullets` (array, optional)
- `rating_breakdown` (object | null, optional)
- `delivery_estimate` (string | null, optional)

## FAQ

### What does "Get Amazon.es product" do?

Fetch one Amazon.es product page by ASIN: name, byline, brand, price and its currency, list price, rating, review count, rating breakdown, availability, breadcrumb, image, feature bullets, description, attributes, variants, deal, badges, delivery estimate, return policy and seller. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant.

### How do I automatically get Amazon.es product on amazon.es?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-product

### Is there a amazon.es API to get Amazon.es product?

You do not need one. "Get Amazon.es product" drives the real amazon.es pages in a browser, so it works whether or not amazon.es offers an API for this.

### What information do I need to provide?

Required: asin. Optional: zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, images, rating, seller, currency, image_url, attributes, breadcrumb, list_price, price_text, description, availability, review_count, return_policy, variant_asins, requested_asin, feature_bullets, rating_breakdown, delivery_estimate.

### Do I need to be logged in to amazon.es?

No. It only uses pages of amazon.es that are reachable without signing in.

### Does it change anything on amazon.es, or only read data?

It only reads. It looks things up on amazon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.es/get-product
