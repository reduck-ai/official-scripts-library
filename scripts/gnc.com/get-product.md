# Get GNC product

Automatically get GNC product on gnc.com. Read one GNC (gnc.com, United States) product page, by its url or its product_id (the ITEM # of the page, which Search GNC products returns). Returns its name, brand, price, price before a discount, subscription price, promotions with their terms, badges, pictures, availability, options such as flavor and count with those out of stock, the other variants with their id and url, the products of a bundle, the details and nutrition text, the rating with its breakdown and the 10 most recent reviews. price is for one purchase, without a subscription or a promo code, in US dollars. For a product with variants, the page shows one of them: read another by its id. availability is the stock line of the page: "In stock", which GNC gives to screen readers only, or the message it shows when the product is not available. GNC shows no delivery line, delivery price or condition on a product page, so these are null. zipCode sets the GNC store nearest to a US ZIP code as "My Store", which ships_to names; prices are the same for every store. When no store is near, GNC keeps the store it chose. A product that GNC no longer has, or a link that opens another product, fails with an error that says so.

- Site: gnc.com
- Address: `reduck/gnc.com/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gnc.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product
```

## Input

- `url` (string, optional): The product's page on gnc.com. Give url or product_id.
- `zipCode` (string, optional): US ZIP code: sets the nearest GNC store. Default: the store GNC chooses for the browser.
- `product_id` (string, optional): GNC's item number, for example "350140", or the id of a bundle. Give url or product_id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it, or when the page could not load its reviews.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page names, in its words, for example "My Store: New York".
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `details` (array, optional)
- `options` (array, optional)
- `reviews` (array | null, optional): The 10 most recent reviews. Null when the page could not load them.
- `savings` (string | null, optional)
- `variants` (array, optional)
- `master_id` (string | null, optional): The id shared by all the variants of the product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `promotions` (array, optional)
- `bundle_items` (array, optional)
- `rating_breakdown` (array, optional)
- `price_per_serving` (string | null, optional)
- `subscription_price` (number | null, optional): The price of the first order with a subscription. Null when the product has none.

## FAQ

### What does "Get GNC product" do?

Read one GNC (gnc.com, United States) product page, by its url or its product_id (the ITEM # of the page, which Search GNC products returns). Returns its name, brand, price, price before a discount, subscription price, promotions with their terms, badges, pictures, availability, options such as flavor and count with those out of stock, the other variants with their id and url, the products of a bundle, the details and nutrition text, the rating with its breakdown and the 10 most recent reviews. price is for one purchase, without a subscription or a promo code, in US dollars. For a product with variants, the page shows one of them: read another by its id. availability is the stock line of the page: "In stock", which GNC gives to screen readers only, or the message it shows when the product is not available. GNC shows no delivery line, delivery price or condition on a product page, so these are null. zipCode sets the GNC store nearest to a US ZIP code as "My Store", which ships_to names; prices are the same for every store. When no store is near, GNC keeps the store it chose. A product that GNC no longer has, or a link that opens another product, fails with an error that says so.

### How do I automatically get GNC product on gnc.com?

Ask an AI agent connected to Reduck to run reduck/gnc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product

### Is there a gnc.com API to get GNC product?

You do not need one. "Get GNC product" drives the real gnc.com pages in a browser, so it works whether or not gnc.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns id, url, name, brand, price, badges, images, rating, details, options, reviews, savings, currency, delivery, ships_to, variants, condition, master_id, breadcrumb, list_price, promotions, availability, bundle_items, review_count, shipping_price, rating_breakdown, price_per_serving, subscription_price.

### Do I need to be logged in to gnc.com?

No. It only uses pages of gnc.com that are reachable without signing in.

### Does it change anything on gnc.com, or only read data?

It only reads. It looks things up on gnc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gnc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gnc.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gnc.com/get-product
