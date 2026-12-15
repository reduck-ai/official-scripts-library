# Get Amazon.co.jp product reviews

Automatically get Amazon.co.jp product reviews on amazon.co.jp. Get the customer reviews of an Amazon.co.jp product, with its rating summary.

- Site: amazon.co.jp
- Address: `reduck/amazon.co.jp/get-product-reviews`
- Updated: 2026-12-14 (v4)
- Author: Reduck AI (reduck)

## About

Use it to read what buyers say about a product before you buy or compare. Each review has its rating, title, text, date, reviewer, verified badge and media. Without an account you get only the top reviews of the product page, with no filters. With a browser signed in to Amazon, you get 10 reviews at a time with sort and filters, and can read the next ones.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.jp/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/get-product-reviews
```

## Input

- `asin` (string, required): 10-character Amazon ASIN.
- `cursor` (string, optional): nextCursor from a previous call with the same ASIN, sortBy and filters. Needs a session.
- `sortBy` (string, optional): recent = most recent; helpful = top reviews. Honoured only with a session.
- `zipCode` (string, optional): Japanese postcode used to pin the store.
- `mediaType` (string, optional): Needs a session.
- `filterByStar` (string, optional): Needs a session.
- `reviewerType` (string, optional): Needs a session.
- `filterByKeyword` (string, optional): Needs a session.

## Output

- `url` (string, required): The product's page (/dp/<ASIN>), as Search Amazon products gives it.
- `source` (string, required): reviews_page = the full reviews list (needs a session); product_page_medley = the top-reviews block an anonymous browser reads, one page, no filters, other stores' reviews mixed in.
- `product` (object, required)
- `reviews` (array, required)
- `nextCursor` (string | null, required)
- `authenticated` (boolean, required)
- `reviewAccess` (string | null, optional)

## FAQ

### What does "Get Amazon.co.jp product reviews" do?

Fetch Amazon.co.jp customer reviews for a product by ASIN. With a signed-in Amazon session it returns 10 reviews at a time, with sort, star, media, verified-purchase and keyword filters, plus a cursor for the next 10. Without a session it returns the top reviews shown on the product page (one page only, no filters, reviews from other Amazon countries included), says so in the result, and fails with a clear error instead of ignoring a filter or cursor it cannot serve. Returns the product's rating summary and each review's rating, title, text, date, reviewer, country, variation, helpful votes, verified badge, Vine badge, images and videos. When Amazon refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Amazon.co.jp product reviews on amazon.co.jp?

Ask an AI agent connected to Reduck to run reduck/amazon.co.jp/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/get-product-reviews

### Is there a amazon.co.jp API to get Amazon.co.jp product reviews?

You do not need one. "Get Amazon.co.jp product reviews" drives the real amazon.co.jp pages in a browser, so it works whether or not amazon.co.jp offers an API for this.

### What information do I need to provide?

Required: asin. Optional: cursor, sortBy, zipCode, mediaType, filterByStar, reviewerType, filterByKeyword.

### What does it return?

It returns url, source, product, reviews, nextCursor, reviewAccess, authenticated.

### Do I need to be logged in to amazon.co.jp?

No. It only uses pages of amazon.co.jp that are reachable without signing in.

### Does it change anything on amazon.co.jp, or only read data?

It only reads. It looks things up on amazon.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.jp/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.jp/get-product-reviews
