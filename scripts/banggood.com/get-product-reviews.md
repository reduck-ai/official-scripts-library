# Get Banggood product reviews

Automatically get Banggood product reviews on banggood.com. Read the customer reviews of one Banggood product from its reviews page, one page at a time as Banggood shows them (its default order, a few reviews per page): each review's star rating, date, text as shown and in its original language, helpful votes, reviewer name, VIP level and country, and its photos. Also returns the product's average rating, the review count and the page count; pass next_page back as page for the next one (null after the last). Takes the product's URL or id, as search-products and get-product return them. A product Banggood does not have is refused with an error.

- Site: banggood.com
- Address: `reduck/banggood.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product-reviews
```

## Input

- `product` (string, required): The product's Banggood URL (…-p-<id>.html) or its numeric id.
- `page` (integer, optional): Reviews page; next_page of the previous call, 1 for the first.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `next_page` (integer | null, required): Pass it as page; null on the last page.
- `product_id` (string, required)
- `rating` (number | null, optional): Out of 5, as the page shows it.
- `page_count` (integer | null, optional)
- `review_count` (integer | null, optional): All reviews, as the page counts them.

## FAQ

### What does "Get Banggood product reviews" do?

Read the customer reviews of one Banggood product from its reviews page, one page at a time as Banggood shows them (its default order, a few reviews per page): each review's star rating, date, text as shown and in its original language, helpful votes, reviewer name, VIP level and country, and its photos. Also returns the product's average rating, the review count and the page count; pass next_page back as page for the next one (null after the last). Takes the product's URL or id, as search-products and get-product return them. A product Banggood does not have is refused with an error.

### How do I automatically get Banggood product reviews on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product-reviews

### Is there a banggood.com API to get Banggood product reviews?

You do not need one. "Get Banggood product reviews" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page.

### What does it return?

It returns url, page, rating, reviews, next_page, page_count, product_id, review_count.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/get-product-reviews
