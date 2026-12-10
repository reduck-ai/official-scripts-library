# Get an Adorama product

Automatically get an Adorama product on adorama.com. Read one Adorama.com product page from its link (the url that List Adorama deals and Search Adorama products return): SKU, title, brand, manufacturer part number, price, price before the reduction, savings in dollars and percent, the end of the sale price when the page states one, stock status, condition, the options of this variant (color, kit), every variant of the product with its link, options, stock and condition, main picture, highlights, what is in the box, description, rating, review count and the share of each star, and the reviews the page shows (author, date, text). A link that is not an Adorama product page fails with an error that says so.

- Site: adorama.com
- Address: `reduck/adorama.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product
```

## Input

- `url` (string, required): Link of the Adorama product page, e.g. https://www.adorama.com/sony-wh-1000xm6-wireless-noise-canceling-headphones/p/sowh1000xm6b.

## Output

- `sku` (string, required): Adorama SKU of the variant shown.
- `url` (string, required): Link of the variant shown.
- `brand` (string | null, optional): Brand.
- `price` (number | null, optional): Price in US dollars.
- `title` (string | null, optional): Product title.
- `rating` (number | null, optional): Average rating out of 5.
- `on_sale` (boolean, optional): True when the price is a sale price.
- `options` (array, optional): Options of this variant.
- `reviews` (array, optional): The reviews the page shows.
- `savings` (number | null, optional): Savings in US dollars.
- `currency` (string, optional): Currency of the prices (USD).
- `includes` (array, optional): What is in the box.
- `mfr_part` (string | null, optional): Manufacturer part number of the variant.
- `variants` (array, optional): Every variant of the product.
- `condition` (string | null, optional): Condition of the variant, e.g. New.
- `image_url` (string | null, optional): Main picture of the variant.
- `highlights` (array, optional): Highlights of the product.
- `list_price` (number | null, optional): Price before the reduction in US dollars, when shown.
- `description` (string | null, optional): Product description.
- `review_count` (integer | null, optional): Number of reviews.
- `sale_ends_at` (string | null, optional): End of the sale price, ISO 8601, when the page states one.
- `stock_status` (string | null, optional): Stock status code of the variant as Adorama gives it, e.g. In.
- `savings_percent` (number | null, optional): Savings in percent.
- `rating_breakdown` (array, optional): Number and share of reviews for each star.

## FAQ

### What does "Get an Adorama product" do?

Read one Adorama.com product page from its link (the url that List Adorama deals and Search Adorama products return): SKU, title, brand, manufacturer part number, price, price before the reduction, savings in dollars and percent, the end of the sale price when the page states one, stock status, condition, the options of this variant (color, kit), every variant of the product with its link, options, stock and condition, main picture, highlights, what is in the box, description, rating, review count and the share of each star, and the reviews the page shows (author, date, text). A link that is not an Adorama product page fails with an error that says so.

### How do I automatically get an Adorama product on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product

### Is there a adorama.com API to get an Adorama product?

You do not need one. "Get an Adorama product" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, brand, price, title, rating, on_sale, options, reviews, savings, currency, includes, mfr_part, variants, condition, image_url, highlights, list_price, description, review_count, sale_ends_at, stock_status, savings_percent, rating_breakdown.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It only reads. It looks things up on adorama.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/get-product
