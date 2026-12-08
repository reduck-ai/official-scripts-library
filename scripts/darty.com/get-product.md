# Get Darty product

Automatically get Darty product on darty.com. Get one Darty.com product with its price in euros, availability, sellers and technical characteristics.

- Site: darty.com
- Address: `reduck/darty.com/get-product`
- Updated: 2026-12-07 (v6)
- Author: Reduck AI (reduck)

## About

Give it the product code that Search Darty products returns. Use it to check a price, compare products or read the full specifications. You get the title, brand, barcode, prices, rating, reviews count, availability, seller, shipping price, category, images and description. An unknown id fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/darty.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product
```

## Input

- `id` (string, required): Darty product code as Search Darty products returns it: digits for a Darty product (for example 8194050), MC and digits for a marketplace product (for example MC351136810).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `currency` (string, required): The currency of price, as a code: EUR.
- `condition` (string | null, required): The state the page shows for the offer of price, in French, for example Neuf or Reconditionné - Parfait. Null when it shows none, as for most offers Darty sells itself. The states of the other sellers' offers are not its condition.
- `attributes` (array, required): Technical characteristics, in page order. Several values of one characteristic are joined with commas.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): What the page shows about stock for the offer, in French: the first delivery line of its buy box (Livré dès demain, Livré dès le 13/01, En stock dans plus de 20 magasins). Null when the buy box draws no delivery line. Never a button's words.
- `requested_id` (string, required)
- `review_count` (integer | null, required): Number of reviews shown beside the rating, null when the page shows none.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional): Seller of the offer shown, DARTY for Darty itself.
- `category` (string | null, optional)
- `delivery` (array, optional): Every delivery line of the buy box, as Darty writes it, for example Livré dès demain and En stock dans plus de 20 magasins.
- `image_url` (string | null, optional)
- `description` (string | null, optional)
- `seller_count` (integer | null, optional): Number of sellers that offer this product.
- `shipping_price` (number | null, optional): Shipping price in euros that Darty states for the offer shown.
- `product_condition` (string | null, optional): Darty's code for the condition, for example neuf.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or InStoreOnly.

## FAQ

### What does "Get Darty product" do?

Fetch one Darty.com product page by its id (the product code that Search Darty products returns, for example 8194050). Returns title, brand, barcode number, price and struck-through list_price in euros, rating, review_count, availability, condition, seller, the number of sellers, shipping price, category, breadcrumb, images, description and the technical characteristics. An unknown id fails with an error that says so. On a managed browser, the site often blocks the run. Use your own browser (a paired device) for reliable runs.

### How do I automatically get Darty product on darty.com?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product

### Is there a darty.com API to get Darty product?

You do not need one. "Get Darty product" drives the real darty.com pages in a browser, so it works whether or not darty.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns id, ean, url, name, brand, price, images, rating, seller, category, currency, delivery, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, seller_count, shipping_price, product_condition, schema_availability.

### Do I need to be logged in to darty.com?

No. It only uses pages of darty.com that are reachable without signing in.

### Does it change anything on darty.com, or only read data?

It only reads. It looks things up on darty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/darty.com/get-product
