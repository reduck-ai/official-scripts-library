# Get Boost Mobile product reviews

Automatically get Boost Mobile product reviews on boostmobile.com. Read the customer reviews of one Boost Mobile product (phone, tablet or watch), from its URL or its id (the name in its URL, such as iphone-17), a page at a time as the shop's reviews panel shows them: 8 on page 1, then 30 a page. Sort as the panel does (highest or lowest rating, most recent, most helpful, most relevant), and filter by stars or by a search word. Returns the product's rating, review count and star breakdown, the number of reviews that match, has_next_page, and each review's rating, title, text, date, author, location, recommendation, helpful votes and pictures. A product with no reviews returns an empty list.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product-reviews
```

## Input

- `id` (string, optional): The name of the product in its URL, for example iphone-17. Give url or id.
- `url` (string, optional): The product page, for example https://www.boostmobile.com/shop/iphone-17.html, as search-products returns it. Give url or id.
- `page` (integer, optional): Page 1 has the first 8 reviews, each next page 30 more, as the panel loads them. has_next_page says when to stop.
- `sort` (string, optional): The order of the reviews panel. highest_rating is the panel's default.
- `stars` (array, optional): Only the reviews with these ratings, for example [5] or [1, 2]. Empty for all.
- `search` (string, optional): Only the reviews that match this word or phrase, as the panel's search box finds them.

## Output

- `page` (integer, required)
- `product` (object, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of reviews that match the stars and search filters.

## FAQ

### What does "Get Boost Mobile product reviews" do?

Read the customer reviews of one Boost Mobile product (phone, tablet or watch), from its URL or its id (the name in its URL, such as iphone-17), a page at a time as the shop's reviews panel shows them: 8 on page 1, then 30 a page. Sort as the panel does (highest or lowest rating, most recent, most helpful, most relevant), and filter by stars or by a search word. Returns the product's rating, review count and star breakdown, the number of reviews that match, has_next_page, and each review's rating, title, text, date, author, location, recommendation, helpful votes and pictures. A product with no reviews returns an empty list.

### How do I automatically get Boost Mobile product reviews on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product-reviews

### Is there a boostmobile.com API to get Boost Mobile product reviews?

You do not need one. "Get Boost Mobile product reviews" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page, sort, stars, search.

### What does it return?

It returns page, product, reviews, has_next_page, total_results.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It only reads. It looks things up on boostmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/get-product-reviews
