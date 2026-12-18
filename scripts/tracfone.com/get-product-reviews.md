# Get Tracfone product reviews

Automatically get Tracfone product reviews on tracfone.com. Read the written reviews of one Tracfone.com product, one page of 8 at a time as its reviews panel shows them, newest first, from the product page URL (as tracfone.com/search-products, tracfone.com/list_deals and tracfone.com/get-product return it) or its page slug. Returns the product's id, the average rating, the number of ratings, the rating breakdown, the number of written reviews, and the page's reviews: title, text, stars, date, nickname, location, recommends, helpful votes, pros and cons, photos and the brand's answer. Pass page for the next reviews while has_next_page is true. A page past the last returns reviews empty, with the total but no product name or rating statistics (the panel sends none for it). A URL that is not a product page is refused.

- Site: tracfone.com
- Address: `reduck/tracfone.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product-reviews
```

## Input

- `url` (string, required): The URL of the product page (https://www.tracfone.com/phone/<slug>), or the slug of a phone page, for example moto-g-power-2025-prepaid.
- `page` (integer, optional): The page of reviews to read, 8 reviews a page as the reviews panel shows them, newest first. Pass the next page while has_next_page is true.

## Output

- `url` (string, required): The product page the reviews belong to.
- `page` (integer, required): The page returned.
- `reviews` (array, required): The reviews of this page, newest first, as the panel lists them. Empty past the last page.
- `product_id` (string, required): The id the reviews panel files the reviews under (the part number of the page, e.g. TFMTXT2515VCP).
- `has_next_page` (boolean, required): True when another page of reviews follows this one.
- `total_reviews` (integer, required): The number of written reviews the panel holds, over every page.
- `rating` (number | null, optional): Average stars out of 5, over every rating.
- `product_name` (string | null, optional)
- `rating_count` (integer | null, optional): All ratings, with or without text.
- `rating_breakdown` (array, optional)
- `recommended_count` (integer | null, optional): Reviewers who said they recommend the product.

## FAQ

### What does "Get Tracfone product reviews" do?

Read the written reviews of one Tracfone.com product, one page of 8 at a time as its reviews panel shows them, newest first, from the product page URL (as tracfone.com/search-products, tracfone.com/list_deals and tracfone.com/get-product return it) or its page slug. Returns the product's id, the average rating, the number of ratings, the rating breakdown, the number of written reviews, and the page's reviews: title, text, stars, date, nickname, location, recommends, helpful votes, pros and cons, photos and the brand's answer. Pass page for the next reviews while has_next_page is true. A page past the last returns reviews empty, with the total but no product name or rating statistics (the panel sends none for it). A URL that is not a product page is refused.

### How do I automatically get Tracfone product reviews on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product-reviews

### Is there a tracfone.com API to get Tracfone product reviews?

You do not need one. "Get Tracfone product reviews" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: page.

### What does it return?

It returns url, page, rating, reviews, product_id, product_name, rating_count, has_next_page, total_reviews, rating_breakdown, recommended_count.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It only reads. It looks things up on tracfone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/get-product-reviews
