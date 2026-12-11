# Get Lazada Singapore product reviews

Automatically get Lazada Singapore product reviews on lazada.sg. Read the reviews of one product of Lazada Singapore, from its URL or its item id, one page of 5 at a time, as the Ratings & Reviews block of the product page gives them: with its sort (default or most recent), its star filter and its tag filter (With images/videos, Repeat customer...). Returns each review's id, rating, reviewer name, date, variant bought, helpful count, text parts with their attribute, pictures and videos, plus the product's average rating and count per star, the review tags with their count and id, the number of reviews and pages for the filters, and next_cursor: pass it back with the same sort and filters for the next page.

- Site: lazada.sg
- Address: `reduck/lazada.sg/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lazada.sg/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product-reviews
```

## Input

- `url` (string, optional): The URL of the product page, as search-products and get-product return it, for example https://www.lazada.sg/products/pdp-i324002223.html. Give url or item_id.
- `sort` (string, optional): default = the order of the product page (Default); recent = the most recent first.
- `cursor` (string, optional): next_cursor of a previous answer with the same product, sort and filters. Omit for the first page.
- `rating` (integer, optional): Only the reviews with this number of stars. Omit for all stars.
- `tag_id` (integer, optional): Only the reviews of one tag, by its id from tags in a previous answer, for example -1 for With images/videos. Omit for all reviews.
- `item_id` (string, optional): The Lazada item id, the number after -i in the URL of the product. Give url or item_id.

## Output

- `url` (string, required): The product page, in the form get-product takes.
- `page` (integer, required): The number of this page of reviews.
- `sort` (string, required): The sort of this page.
- `tags` (array, required): The tags the reviews block offers as filters, with their review count. Pass an id as tag_id.
- `rating` (integer | null, required): The star filter of this page; null for all stars.
- `tag_id` (integer | null, required): The tag filter of this page; null for all reviews.
- `item_id` (string, required)
- `product` (object, required)
- `reviews` (array, required): The reviews of this page, at most 5.
- `next_cursor` (string | null, required): Pass it as cursor, with the same sort and filters, for the next page. Null on the last page.
- `total_pages` (integer, required): The number of pages of 5 reviews for these filters.
- `total_reviews` (integer, required): The number of reviews that match the star and tag filters.

## FAQ

### What does "Get Lazada Singapore product reviews" do?

Read the reviews of one product of Lazada Singapore, from its URL or its item id, one page of 5 at a time, as the Ratings & Reviews block of the product page gives them: with its sort (default or most recent), its star filter and its tag filter (With images/videos, Repeat customer...). Returns each review's id, rating, reviewer name, date, variant bought, helpful count, text parts with their attribute, pictures and videos, plus the product's average rating and count per star, the review tags with their count and id, the number of reviews and pages for the filters, and next_cursor: pass it back with the same sort and filters for the next page.

### How do I automatically get Lazada Singapore product reviews on lazada.sg?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product-reviews

### Is there a lazada.sg API to get Lazada Singapore product reviews?

You do not need one. "Get Lazada Singapore product reviews" drives the real lazada.sg pages in a browser, so it works whether or not lazada.sg offers an API for this.

### What information do I need to provide?

Optional: url, sort, cursor, rating, tag_id, item_id.

### What does it return?

It returns url, page, sort, tags, rating, tag_id, item_id, product, reviews, next_cursor, total_pages, total_reviews.

### Do I need to be logged in to lazada.sg?

No. It only uses pages of lazada.sg that are reachable without signing in.

### Does it change anything on lazada.sg, or only read data?

It only reads. It looks things up on lazada.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lazada.sg/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lazada.sg/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lazada.sg/get-product-reviews
