# Get Adorama product reviews

Automatically get Adorama product reviews on adorama.com. Read the customer reviews of one Adorama (adorama.com, US) product from its product page link, 10 per page, newest first, as the reviews widget of the page shows them: id, rating, title, text, date, reviewer nickname, recommended answer, helpful votes, the site a syndicated review comes from, and photos. Also gives the number of reviews and has_next_page. Use page to read the next reviews. A product with no review gives an empty list.

- Site: adorama.com
- Address: `reduck/adorama.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product-reviews
```

## Input

- `product` (string, required): Link of an Adorama product page (https://www.adorama.com/<name>/p/<sku>), as Get Adorama product or Search Adorama products give it.
- `page` (integer, optional): Page of reviews, 10 per page, 1-based. Stop when has_next_page is false.

## Output

- `page` (integer, required)
- `total` (integer | null, required): Reviews the widget lists for this product.
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `sku` (string | null, optional): Item the reviews are attached to, as the reviews widget names it.

## FAQ

### What does "Get Adorama product reviews" do?

Read the customer reviews of one Adorama (adorama.com, US) product from its product page link, 10 per page, newest first, as the reviews widget of the page shows them: id, rating, title, text, date, reviewer nickname, recommended answer, helpful votes, the site a syndicated review comes from, and photos. Also gives the number of reviews and has_next_page. Use page to read the next reviews. A product with no review gives an empty list.

### How do I automatically get Adorama product reviews on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product-reviews

### Is there a adorama.com API to get Adorama product reviews?

You do not need one. "Get Adorama product reviews" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page.

### What does it return?

It returns sku, page, total, reviews, has_next_page.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It only reads. It looks things up on adorama.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/get-product-reviews
