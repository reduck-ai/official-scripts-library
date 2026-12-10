# Get Crutchfield product reviews

Automatically get Crutchfield product reviews on crutchfield.com. Read the customer reviews of one Crutchfield.com product, from its link or its item number, one page at a time (20, 40 or 60 reviews a page), in one of the orders Crutchfield offers (newest, rating high to low, rating low to high, most helpful), optionally only the reviews with a given number of stars. Gives the product's review count, average rating and the count and share of each star, and for each review: author name and location, title, rating, date, text, pros and cons, whether it is a verified purchase, and how many found it helpful. A product with no reviews gives an empty list. An item number Crutchfield does not know fails with an error that says so.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product-reviews
```

## Input

- `sku` (string, optional): Crutchfield item number (the id after p_ in a product link), e.g. 749607S3WH. Give url or sku.
- `url` (string, optional): Link of the Crutchfield product page. Give url or sku.
- `page` (integer, optional): Page of reviews. has_next_page says when to stop.
- `sort` (string, optional): Order of the reviews, as Crutchfield's sort menu offers it.
- `rating` (integer, optional): Only the reviews with this number of stars.
- `per_page` (integer, optional): Reviews per page, as Crutchfield offers it.

## Output

- `sku` (string, required): Crutchfield item number of the product.
- `page` (integer, required): The page returned.
- `reviews` (array, required): The reviews of this page, in the order asked.
- `has_next_page` (boolean, required): True when more reviews come after this page.
- `url` (string, optional): Link of the product page.
- `title` (string | null, optional): Product title.
- `page_count` (integer | null, optional): Number of pages Crutchfield gives for these reviews.
- `review_count` (integer | null, optional): Number of reviews of the product.
- `average_rating` (number | null, optional): Average rating out of 5; null when there is no review.
- `filtered_count` (integer | null, optional): Number of reviews that match the rating asked (all of them without rating).
- `rating_breakdown` (array, optional): Count and share of reviews for each number of stars.

## FAQ

### What does "Get Crutchfield product reviews" do?

Read the customer reviews of one Crutchfield.com product, from its link or its item number, one page at a time (20, 40 or 60 reviews a page), in one of the orders Crutchfield offers (newest, rating high to low, rating low to high, most helpful), optionally only the reviews with a given number of stars. Gives the product's review count, average rating and the count and share of each star, and for each review: author name and location, title, rating, date, text, pros and cons, whether it is a verified purchase, and how many found it helpful. A product with no reviews gives an empty list. An item number Crutchfield does not know fails with an error that says so.

### How do I automatically get Crutchfield product reviews on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product-reviews

### Is there a crutchfield.com API to get Crutchfield product reviews?

You do not need one. "Get Crutchfield product reviews" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, page, sort, rating, per_page.

### What does it return?

It returns sku, url, page, title, reviews, page_count, review_count, has_next_page, average_rating, filtered_count, rating_breakdown.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/get-product-reviews
