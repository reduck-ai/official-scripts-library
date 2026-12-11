# Get Element Electronics product reviews

Automatically get Element Electronics product reviews on elementelectronics.com. Read the reviews of one Element Electronics product from its page URL, one page of the store's reviews widget at a time (8 reviews a page), newest first: each review's id, stars, title, text, reviewer and the date the widget shows. Also returns the range the widget states (for example 1 to 8 of 37) and whether a next page exists.

- Site: elementelectronics.com
- Address: `reduck/elementelectronics.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elementelectronics.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product-reviews
```

## Input

- `product` (string, required): The product page URL on elementelectronics.com (/product/...), as search-products returns it.
- `page` (integer, optional): The page of the reviews widget, from 1.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `model` (string | null, optional)
- `total` (integer | null, optional)
- `range_text` (string | null, optional): The range the widget states, for example 1 to 8 of 37 Reviews.

## FAQ

### What does "Get Element Electronics product reviews" do?

Read the reviews of one Element Electronics product from its page URL, one page of the store's reviews widget at a time (8 reviews a page), newest first: each review's id, stars, title, text, reviewer and the date the widget shows. Also returns the range the widget states (for example 1 to 8 of 37) and whether a next page exists.

### How do I automatically get Element Electronics product reviews on elementelectronics.com?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product-reviews

### Is there a elementelectronics.com API to get Element Electronics product reviews?

You do not need one. "Get Element Electronics product reviews" drives the real elementelectronics.com pages in a browser, so it works whether or not elementelectronics.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page.

### What does it return?

It returns url, page, model, total, reviews, range_text, has_next_page.

### Do I need to be logged in to elementelectronics.com?

No. It only uses pages of elementelectronics.com that are reachable without signing in.

### Does it change anything on elementelectronics.com, or only read data?

It only reads. It looks things up on elementelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elementelectronics.com/get-product-reviews
