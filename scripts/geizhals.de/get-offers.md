# Get Geizhals.de offers

Automatically get Geizhals.de offers on geizhals.de. Get one product of the Geizhals.de price comparison by its product id: name, pictures, lowest price in euros, GTIN, model number, category path, specifications, test score, user rating, the latest reviews, and one page of its offers, cheapest first, 30 a page. Each offer gives the shop, its price, the link to the shop, the shop's own title, delivery time, shipping costs as the shop writes them, payment methods, coupon, the shop's country and rating, and when the price was read. Optional: rank by price with shipping, choose the countries of the shops, or keep only offers in stock. The id of a group of variants (v and a number) returns its variants, each with its own product id, and no offer. A product nobody sells now returns an empty list of offers. An unknown id fails with a message that says so.

- Site: geizhals.de
- Address: `reduck/geizhals.de/get-offers`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/geizhals.de/get-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/geizhals.de/get-offers
```

## Input

- `product_id` (string, required): The product_id of a result of search-offers or list_deals, or the number after a in a product link (…-a3639528.html). For a group of variants, v and its number (v211250).
- `offers_page` (integer, optional): Page of the offers, 30 a page. has_next_page says when to stop.
- `availability` (string, optional): Only offers in stock at the shop, or in stock and deliverable soon. any keeps them all.
- `include_shipping` (boolean, optional): Rank the offers by their price with shipping, at the cheapest way to pay, and give shipping_price and total_price.
- `seller_countries` (string, optional): Where the shops are: Germany and Austria (the site's default), Germany only, or all countries.

## Output

- `url` (string, required): The product's page on Geizhals.
- `name` (string, required)
- `type` (string, required): product: one product. variants: a group of variants, which lists its products in variants and has no offer of its own.
- `price` (number | null, required): The lowest price the site gives for the product with these filters, with shipping when include_shipping is set. Null when nobody sells it, and for a group of variants, where each variant has its own.
- `images` (array, required): The pictures of the gallery, main one first.
- `offers` (array, required): One page of the offers, cheapest first; with include_shipping, those whose shipping only the shop knows come last. Empty past the last page.
- `currency` (string | null, required): The currency of every price, as a code: EUR.
- `variants` (array, required): For a group of variants, its products. Empty for a product.
- `product_id` (string, required)
- `offers_page` (integer, required)
- `has_next_page` (boolean, required)
- `gtin` (string | null, optional)
- `rating` (number | null, optional): Average user rating, out of 5.
- `details` (array, optional): Specifications, as the site writes them.
- `reviews` (array | null, optional): The latest reviews, 10 at most. Null when the page did not load them, and for a group of variants.
- `breadcrumb` (array, optional): The category path, top first.
- `test_label` (string | null, optional): How many tests the score comes from, as the site writes it.
- `test_score` (integer | null, optional): Average score of product tests, out of 100.
- `offer_count` (integer | null, optional): How many offers the page says there are, with these filters.
- `model_number` (string | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get Geizhals.de offers" do?

Get one product of the Geizhals.de price comparison by its product id: name, pictures, lowest price in euros, GTIN, model number, category path, specifications, test score, user rating, the latest reviews, and one page of its offers, cheapest first, 30 a page. Each offer gives the shop, its price, the link to the shop, the shop's own title, delivery time, shipping costs as the shop writes them, payment methods, coupon, the shop's country and rating, and when the price was read. Optional: rank by price with shipping, choose the countries of the shops, or keep only offers in stock. The id of a group of variants (v and a number) returns its variants, each with its own product id, and no offer. A product nobody sells now returns an empty list of offers. An unknown id fails with a message that says so.

### How do I automatically get Geizhals.de offers on geizhals.de?

Ask an AI agent connected to Reduck to run reduck/geizhals.de/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/geizhals.de/get-offers

### Is there a geizhals.de API to get Geizhals.de offers?

You do not need one. "Get Geizhals.de offers" drives the real geizhals.de pages in a browser, so it works whether or not geizhals.de offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: offers_page, availability, include_shipping, seller_countries.

### What does it return?

It returns url, gtin, name, type, price, images, offers, rating, details, reviews, currency, variants, breadcrumb, product_id, test_label, test_score, offer_count, offers_page, model_number, review_count, has_next_page.

### Do I need to be logged in to geizhals.de?

No. It only uses pages of geizhals.de that are reachable without signing in.

### Does it change anything on geizhals.de, or only read data?

It only reads. It looks things up on geizhals.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/geizhals.de/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/geizhals.de/get-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/geizhals.de/get-offers
