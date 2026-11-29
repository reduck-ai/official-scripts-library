# Get Ulta Beauty product

Automatically get Ulta Beauty product on ulta.com. Read one Ulta Beauty (ulta.com) product page by its link, or by its product id with an optional sku id. You get the product id, the sku id of the shade or size shown, the link, the name, the brand, the shade or size name, the size, the price and the regular price in US dollars, the availability, the rating, the review count, the badges, the category path, the highlights, the description, the usage, the ingredients, the images, and every shade or size of the product with its sku id, name, description, availability and link. Pass a sku id from this list to Add a product to the Ulta Beauty cart. Without a sku, the page shows its default shade or size. An unknown product id, a sku the product does not have and a link that is not a product page fail with an error that says so.

- Site: ulta.com
- Address: `reduck/ulta.com/get-product`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ulta.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ulta.com/get-product
```

## Input

- `url` (string, optional): Ulta Beauty product link (https://www.ulta.com/p/<name>-<product id>?sku=<sku id>), as returned by Search Ulta Beauty products. Its sku selects the shade or size.
- `sku_id` (string, optional): Sku id of the shade or size (sku_id of a variant of Get Ulta Beauty product). It replaces the sku of the url.
- `product_id` (string, optional): Ulta Beauty product id (product_id of Search Ulta Beauty products), e.g. pimprod2046768 or mkt77015844. Used when no url is given.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `sku_id` (string, required): Sku of the shade or size the page shows.
- `product_id` (string, required)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Current price of the sku in US dollars.
- `usage` (string | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Null when the product has no review.
- `currency` (string, optional)
- `variants` (array, optional): Every shade or size of the product, each with the sku_id to pass to Add a product to the Ulta Beauty cart. A product with no shade or size choice can give an empty list.
- `available` (boolean | null, optional)
- `categories` (array, optional)
- `highlights` (array, optional)
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `review_count` (integer | null, optional): Null when the product has no review.
- `variant_name` (string | null, optional): Name of the shade or size shown.
- `variant_type` (string | null, optional): What the variants differ in, as the site names it (Color, Size...).
- `regular_price` (number | null, optional): Regular price when the sku is on sale, else null.

## FAQ

### What does "Get Ulta Beauty product" do?

Read one Ulta Beauty (ulta.com) product page by its link, or by its product id with an optional sku id. You get the product id, the sku id of the shade or size shown, the link, the name, the brand, the shade or size name, the size, the price and the regular price in US dollars, the availability, the rating, the review count, the badges, the category path, the highlights, the description, the usage, the ingredients, the images, and every shade or size of the product with its sku id, name, description, availability and link. Pass a sku id from this list to Add a product to the Ulta Beauty cart. Without a sku, the page shows its default shade or size. An unknown product id, a sku the product does not have and a link that is not a product page fail with an error that says so.

### How do I automatically get Ulta Beauty product on ulta.com?

Ask an AI agent connected to Reduck to run reduck/ulta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/get-product

### Is there a ulta.com API to get Ulta Beauty product?

You do not need one. "Get Ulta Beauty product" drives the real ulta.com pages in a browser, so it works whether or not ulta.com offers an API for this.

### What information do I need to provide?

Optional: url, sku_id, product_id.

### What does it return?

It returns url, name, size, brand, price, usage, badges, images, rating, sku_id, currency, variants, available, categories, highlights, product_id, description, ingredients, review_count, variant_name, variant_type, regular_price.

### Do I need to be logged in to ulta.com?

No. It only uses pages of ulta.com that are reachable without signing in.

### Does it change anything on ulta.com, or only read data?

It only reads. It looks things up on ulta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ulta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ulta.com/get-product
