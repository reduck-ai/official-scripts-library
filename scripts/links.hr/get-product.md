# Get links.hr product

Automatically get links.hr product on links.hr. Read one product of the Links (links.hr) Croatian electronics shop from its URL: name, Links code (sku), manufacturer part number, manufacturer, price and price before the discount in euros, the earlier reference price with its label, the discount badge and the promotion with its dates, the webshop availability and the availability in each store, the variant groups the page offers (series, memory, colour, condition) with the selected option and the link to each other one, rating out of 5 and review count with the link to the reviews page, like count, warranty, pictures, breadcrumb categories and specifications. The condition is given only inside variants, so condition is null. The page shows delivery terms only as a general list of carriers and prices by parcel weight, so shipping_price and delivery are null. A link to a product that no longer exists fails with cause "not_found".

- Site: links.hr
- Address: `reduck/links.hr/get-product`
- Updated: 2026-12-19 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/links.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/links.hr/get-product
```

## Input

- `url` (string, required): The product's URL on links.hr, as search-products gives it (https://www.links.hr/hr/<slug>).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (null, required): Null: the page shows no delivery line for this product, only the shop's general delivery terms.
- `condition` (null, required): Null: the page states the condition only as one of its variant groups; read it in variants.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page gives delivery prices only by carrier and parcel weight, not for this product.
- `mpn` (string | null, optional)
- `sku` (string | null, optional)
- `badges` (array, optional)
- `variants` (array, optional): The variant groups the page offers, by their heading, with each option; the condition group (Stanje) is one of them.
- `warranty` (string | null, optional)
- `promotion` (string | null, optional)
- `categories` (array, optional)
- `like_count` (number | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `reviews_url` (string | null, optional)
- `manufacturer` (string | null, optional)
- `discount_label` (string | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `reference_price` (number | null, optional)
- `store_availability` (array, optional)
- `reference_price_label` (string | null, optional)

## FAQ

### What does "Get links.hr product" do?

Read one product of the Links (links.hr) Croatian electronics shop from its URL: name, Links code (sku), manufacturer part number, manufacturer, price and price before the discount in euros, the earlier reference price with its label, the discount badge and the promotion with its dates, the webshop availability and the availability in each store, the variant groups the page offers (series, memory, colour, condition) with the selected option and the link to each other one, rating out of 5 and review count with the link to the reviews page, like count, warranty, pictures, breadcrumb categories and specifications. The condition is given only inside variants, so condition is null. The page shows delivery terms only as a general list of carriers and prices by parcel weight, so shipping_price and delivery are null. A link to a product that no longer exists fails with cause "not_found".

### How do I automatically get links.hr product on links.hr?

Ask an AI agent connected to Reduck to run reduck/links.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/get-product

### Is there a links.hr API to get links.hr product?

You do not need one. "Get links.hr product" drives the real links.hr pages in a browser, so it works whether or not links.hr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns mpn, sku, url, name, price, badges, images, rating, currency, delivery, variants, warranty, condition, promotion, categories, like_count, list_price, price_text, product_id, reviews_url, availability, manufacturer, review_count, discount_label, shipping_price, specifications, list_price_text, reference_price, store_availability, reference_price_label.

### Do I need to be logged in to links.hr?

No. It only uses pages of links.hr that are reachable without signing in.

### Does it change anything on links.hr, or only read data?

It only reads. It looks things up on links.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/links.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/links.hr/get-product
