# Get Onkyo USA product

Automatically get Onkyo USA product on onkyousa.com. Read one product of the Onkyo US store (onkyo.com, formerly onkyousa.com) from its page URL, as list_deals returns it. Returns the model name, product type, description, gallery images, and one variant per finish with its SKU, title, price, price before discount, amount and percent off, the discount label the page shows (for example "43% OFF"), the unit the price is for ("each", "pair"), stock status, low-stock count and pre-order flag. Also returns the Bazaarvoice rating and review count, and the first reviews the page shows (up to 8) with their rating, title, text, nickname, date and photos; get-product-reviews gives them all. A URL of another site is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product
```

## Input

- `url` (string, required): The product page on onkyo.com, as list_deals returns it (for example https://onkyo.com/home-audio/gx-30arc).

## Output

- `url` (string, required): The product page read.
- `name` (string, required): The model name of the page.
- `variants` (array, required): One entry per finish the page sells.
- `images` (array, optional): The pictures of the product's gallery, in page order.
- `rating` (number | null, optional): Average stars out of 5. Null when the run could not read the rating.
- `reviews` (array | null, optional): The reviews the page shows first (up to 8, newest first by default). get-product-reviews gives them all. Null when the run could not read them.
- `subtitle` (string | null, optional): The line under the name (for example "Powered Monitors").
- `description` (string | null, optional): The product's description in the page's data.
- `review_count` (integer | null, optional): The number of reviews the rating is the average of.
- `reviews_total` (integer | null, optional): The number of reviews with text, of which reviews is the first page.

## FAQ

### What does "Get Onkyo USA product" do?

Read one product of the Onkyo US store (onkyo.com, formerly onkyousa.com) from its page URL, as list_deals returns it. Returns the model name, product type, description, gallery images, and one variant per finish with its SKU, title, price, price before discount, amount and percent off, the discount label the page shows (for example "43% OFF"), the unit the price is for ("each", "pair"), stock status, low-stock count and pre-order flag. Also returns the Bazaarvoice rating and review count, and the first reviews the page shows (up to 8) with their rating, title, text, nickname, date and photos; get-product-reviews gives them all. A URL of another site is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically get Onkyo USA product on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product

### Is there a onkyousa.com API to get Onkyo USA product?

You do not need one. "Get Onkyo USA product" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, images, rating, reviews, subtitle, variants, description, review_count, reviews_total.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It only reads. It looks things up on onkyousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/get-product
