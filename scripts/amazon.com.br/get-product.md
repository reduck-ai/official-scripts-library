# Get Amazon.com.br product

Automatically get Amazon.com.br product on amazon.com.br. Get an Amazon.com.br product page: title, price, rating, availability, variants, delivery estimate and seller.

- Site: amazon.com.br
- Address: `reduck/amazon.com.br/get-product`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check the price and details of one product. Give the product's id (ASIN). You also get the feature bullets, description, attributes, deals and badges such as Amazon's Choice. The product id in the answer can be different when Amazon picks a variant. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product
```

## Input

- `asin` (string, required): 10-character Amazon ASIN, as in /dp/<ASIN>.
- `zipCode` (string, optional): Brazilian postcode used to pin the store location.

## Output

- `url` (string, required)
- `zip` (string, required)
- `asin` (string | null, required)
- `deal` (object | null, required): The deal the page shows: Amazon deal id, badge text as shown, end time (ISO 8601 UTC). Null when there is no deal.
- `name` (string | null, required)
- `price` (number | null, required): Featured-offer price, in currency. Null when no buy-now price shows (e.g. a Kindle title not available for purchase).
- `badges` (array, required)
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

### What does "Get Amazon.com.br product" do?

Fetch one Amazon.com.br product page by ASIN: name, byline, brand, price and its currency, list price, rating, review count, rating breakdown, availability, breadcrumb, image, feature bullets, description, attributes, variants, deal, badges, delivery estimate, return policy and seller. deal is the deal the page shows: its id, its label as Amazon writes it and its end time. badges are the other badges next to the title, for example Amazon's Choice. The returned asin can differ from the requested one when Amazon resolves a variant.

### How do I automatically get Amazon.com.br product on amazon.com.br?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product

### Is there a amazon.com.br API to get Amazon.com.br product?

You do not need one. "Get Amazon.com.br product" drives the real amazon.com.br pages in a browser, so it works whether or not amazon.com.br offers an API for this.

### What information do I need to provide?

Required: asin. Optional: zipCode.

### What does it return?

It returns url, zip, asin, deal, name, brand, price, badges, byline, images, rating, seller, currency, image_url, attributes, breadcrumb, list_price, price_text, description, availability, review_count, return_policy, variant_asins, requested_asin, feature_bullets, rating_breakdown, delivery_estimate.

### Do I need to be logged in to amazon.com.br?

No. It only uses pages of amazon.com.br that are reachable without signing in.

### Does it change anything on amazon.com.br, or only read data?

It only reads. It looks things up on amazon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com.br/get-product
