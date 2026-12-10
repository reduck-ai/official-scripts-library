# Get Bose US product reviews

Automatically get Bose US product reviews on bose.com. Read the customer reviews of one product of Bose's US store (bose.com), from its URL or product id, one page of up to 30 at a time, newest first. Returns, for each review, its id, title, star rating, author nickname, publication date and text, plus has_more to know when to ask for the next page.

- Site: bose.com
- Address: `reduck/bose.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product-reviews
```

## Input

- `url` (string, optional): Product page on www.bose.com, e.g. a url from search-products or get-product.
- `page` (integer, optional): Page of reviews (30 a page, newest first). has_more says when to stop.
- `product_id` (string, optional): Bose product id, e.g. QCUH2-HEADPHONEARN. Give url or product_id.

## Output

- `url` (string, required): The review page read.
- `page` (integer, required)
- `total` (integer | null, required): Number of reviews of the product, as Bazaarvoice counts them.
- `reviews` (array, required): The reviews of the page, in its order. Empty past the last page.
- `has_more` (boolean, required): True when the page links a next page of reviews.
- `requested` (string, required): The url or product_id passed in.
- `product_id` (string, required): Bose product id of the reviews.

## FAQ

### What does "Get Bose US product reviews" do?

Read the customer reviews of one product of Bose's US store (bose.com), from its URL or product id, one page of up to 30 at a time, newest first. Returns, for each review, its id, title, star rating, author nickname, publication date and text, plus has_more to know when to ask for the next page.

### How do I automatically get Bose US product reviews on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product-reviews

### Is there a bose.com API to get Bose US product reviews?

You do not need one. "Get Bose US product reviews" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Optional: url, page, product_id.

### What does it return?

It returns url, page, total, reviews, has_more, requested, product_id.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/get-product-reviews
