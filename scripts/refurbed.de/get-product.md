# Get refurbed.de product

Automatically get refurbed.de product on refurbed.de. Read one product of refurbed.de, the German shop of refurbished tech, from its URL (as search-products and list_deals return it, with or without the offer part of the path). Returns the offer the page shows: product, offer and variant ids, name and variant name (for example "256 GB | Dual-SIM (2 x eSIM) | schwarz"), brand, description, category path, price in euros as a number and as written, condition and the site's grading, availability with the stock line, delivery estimate, shipping cost, return days, seller and the country it ships from, tags (for example "Bester Deal"), rating and review count, images, the options of the page (appearance, battery, storage, colour, SIM) with each choice's URL and its price difference as the page writes it, and the product's variants (colour and storage) with their price and URL. The text of the reviews is not on the product page: get-product-reviews reads it. A URL that is not a refurbed.de product page is refused. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product
```

## Input

- `url` (string, required): A refurbed.de product page: https://www.refurbed.de/p/iphone-15/ (the offer the site picks) or https://www.refurbed.de/p/iphone-15/98158/ (one offer), as search-products returns it. A path such as /p/iphone-15/ is accepted too.

## Output

- `url` (string, required): The URL of the offer shown.
- `name` (string, required)
- `price` (number, required)
- `images` (array, required)
- `options` (array, required): The choices of the page (appearance, battery, storage, colour, SIM).
- `variants` (array, required): The colour and storage variants of the product, from the page's data.
- `tags` (array, optional)
- `brand` (string | null, optional)
- `rating` (number | null, optional): Average rating out of 5.
- `seller` (string | null, optional)
- `grading` (string | null, optional): The site's grade of the offer (A, B, C...); the appearance option gives its name.
- `currency` (string | null, optional)
- `offer_id` (string | null, optional): The seller's offer shown, the one a cart takes.
- `condition` (string | null, optional): The condition of the page's data, for example RefurbishedCondition.
- `price_text` (string | null, optional): The price as the page writes it.
- `product_id` (string | null, optional)
- `ships_from` (string | null, optional)
- `stock_text` (string | null, optional): The stock line as the page writes it, for example "auf Lager".
- `breadcrumbs` (array, optional)
- `description` (string | null, optional): The product description of the page's data, which the site shortens with an ellipsis.
- `instance_id` (string | null, optional): The variant (storage, colour, SIM, grade) of the offer, as in the offer URL.
- `return_days` (integer | null, optional)
- `availability` (string | null, optional): InStock or OutOfStock, from the page's data.
- `review_count` (integer | null, optional)
- `variant_name` (string | null, optional): The variant as the page writes it under the name.
- `shipping_cost` (number | null, optional)
- `delivery_estimate` (string | null, optional): The delivery date the page shows, as written.

## FAQ

### What does "Get refurbed.de product" do?

Read one product of refurbed.de, the German shop of refurbished tech, from its URL (as search-products and list_deals return it, with or without the offer part of the path). Returns the offer the page shows: product, offer and variant ids, name and variant name (for example "256 GB | Dual-SIM (2 x eSIM) | schwarz"), brand, description, category path, price in euros as a number and as written, condition and the site's grading, availability with the stock line, delivery estimate, shipping cost, return days, seller and the country it ships from, tags (for example "Bester Deal"), rating and review count, images, the options of the page (appearance, battery, storage, colour, SIM) with each choice's URL and its price difference as the page writes it, and the product's variants (colour and storage) with their price and URL. The text of the reviews is not on the product page: get-product-reviews reads it. A URL that is not a refurbed.de product page is refused. Texts are in German.

### How do I automatically get refurbed.de product on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product

### Is there a refurbed.de API to get refurbed.de product?

You do not need one. "Get refurbed.de product" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, tags, brand, price, images, rating, seller, grading, options, currency, offer_id, variants, condition, price_text, product_id, ships_from, stock_text, breadcrumbs, description, instance_id, return_days, availability, review_count, variant_name, shipping_cost, delivery_estimate.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It only reads. It looks things up on refurbed.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/get-product
