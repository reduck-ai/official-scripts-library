# Get Verizon product reviews

Automatically get Verizon product reviews on verizon.com. Read the customer reviews of one Verizon device, 10 a page, newest first, as the Reviews section of its product page lists them: each review's id, stars, title, text, date, the reviewer's nickname and location, whether they recommend it, helpful and not-helpful votes, whether it is incentivized, and its photos. Give the product page URL (as get-product, search-products and list_deals return it) and a page number; total_reviews, page_count and has_next_page say how far to go. A page past the last returns an empty list. Verizon blocks product pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: verizon.com
- Address: `reduck/verizon.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/get-product-reviews
```

## Input

- `url` (string, required): The product page, e.g. https://www.verizon.com/smartphones/samsung-galaxy-s26-fe/, or its path.
- `page` (integer, optional): Review page, 10 reviews a page, newest first.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `page_count` (integer | null, optional)
- `product_id` (string | null, optional)
- `total_reviews` (integer | null, optional)

## FAQ

### What does "Get Verizon product reviews" do?

Read the customer reviews of one Verizon device, 10 a page, newest first, as the Reviews section of its product page lists them: each review's id, stars, title, text, date, the reviewer's nickname and location, whether they recommend it, helpful and not-helpful votes, whether it is incentivized, and its photos. Give the product page URL (as get-product, search-products and list_deals return it) and a page number; total_reviews, page_count and has_next_page say how far to go. A page past the last returns an empty list. Verizon blocks product pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically get Verizon product reviews on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/get-product-reviews

### Is there a verizon.com API to get Verizon product reviews?

You do not need one. "Get Verizon product reviews" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page.

### What does it return?

It returns url, page, reviews, page_count, product_id, has_next_page, total_reviews.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It only reads. It looks things up on verizon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/get-product-reviews
