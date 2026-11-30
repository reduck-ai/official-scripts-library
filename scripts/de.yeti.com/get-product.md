# Get YETI Germany product

Automatically get YETI Germany product on de.yeti.com. Read one product of the YETI Germany store (de.yeti.com, prices in euros, texts in German) from its handle or product link: product id, title, series, name, subline, product type, price and struck-through price in euros, whether it can be bought, its color, its variants with SKU, barcode and availability, the other colors and sizes of the product (each its own product, with its handle and link), description, features, breadcrumb, images, and the rating, review count and rating distribution from its reviews, with the id Get YETI Germany product reviews takes. A handle the store does not know fails with an error that says so. Works on a managed browser without a proxy.

- Site: de.yeti.com
- Address: `reduck/de.yeti.com/get-product`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/de.yeti.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product
```

## Input

- `product` (string, required): The product's handle (rambler-20-tumbler-navy, as Search YETI Germany products returns it) or its link on de.yeti.com.

## Output

- `url` (string, required)
- `price` (number | null, required): Price in euros.
- `sizes` (array, required): The sizes the page offers, each its own product in this color. Empty when the product has one size.
- `title` (string, required): The store's title of the product.
- `colors` (array, required): Every color the page offers, this one included (current): each color is its own product.
- `handle` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, null with no review.
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `variants` (array, required)
- `available` (boolean, required): Whether the store sells it online now.
- `product_id` (string, required)
- `review_count` (integer, required)
- `review_product_id` (string | null, required): The id Get YETI Germany product reviews takes. Every color and size of one product shares its reviews.
- `name` (string | null, optional)
- `type` (string | null, optional): The store's product type, for example Drinkware > Tumbler > R20 Tumbler.
- `color` (string | null, optional): The color of this product, as the page names it.
- `series` (string | null, optional): The product line the page names first, for example Rambler®.
- `vendor` (string | null, optional)
- `subline` (string | null, optional): The line under the name, for example Mit MagSlider™ Deckel.
- `features` (array, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `compare_at_price` (number | null, optional): Struck-through price in euros when the product is on sale, else null.
- `recommended_count` (integer | null, optional): How many reviewers recommend the product.
- `rating_distribution` (object, optional): Number of reviews per star, e.g. {"5_star": 985}.

## FAQ

### What does "Get YETI Germany product" do?

Read one product of the YETI Germany store (de.yeti.com, prices in euros, texts in German) from its handle or product link: product id, title, series, name, subline, product type, price and struck-through price in euros, whether it can be bought, its color, its variants with SKU, barcode and availability, the other colors and sizes of the product (each its own product, with its handle and link), description, features, breadcrumb, images, and the rating, review count and rating distribution from its reviews, with the id Get YETI Germany product reviews takes. A handle the store does not know fails with an error that says so. Works on a managed browser without a proxy.

### How do I automatically get YETI Germany product on de.yeti.com?

Ask an AI agent connected to Reduck to run reduck/de.yeti.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product

### Is there a de.yeti.com API to get YETI Germany product?

You do not need one. "Get YETI Germany product" drives the real de.yeti.com pages in a browser, so it works whether or not de.yeti.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, type, color, price, sizes, title, colors, handle, images, rating, series, vendor, subline, currency, features, variants, available, breadcrumb, product_id, description, review_count, compare_at_price, recommended_count, review_product_id, rating_distribution.

### Do I need to be logged in to de.yeti.com?

No. It only uses pages of de.yeti.com that are reachable without signing in.

### Does it change anything on de.yeti.com, or only read data?

It only reads. It looks things up on de.yeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/de.yeti.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/de.yeti.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/de.yeti.com/get-product
