# Get Electronic Express product reviews

Automatically get Electronic Express product reviews on electronicexpress.com. Read the written reviews of one Electronic Express product, 30 at a time, from its catalog id or its URL (as search-products and get-product return them), in the site's default order (most relevant first). Returns the total number of reviews, the average rating, and for each review its rating, title, text, author nickname, date, whether the author recommends the product, helpful votes, badges, the brand that syndicated it, photos and the brand's replies. Pass next_offset back as offset for the next page; it is null after the last page. A product with no written review returns an empty list.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product-reviews
```

## Input

- `id` (string, optional): The number after /catalog/ in a product URL, as search-products returns it. Use it or url.
- `url` (string, optional): The product's electronicexpress.com URL (/catalog/<id>/...). Use it or id.
- `offset` (integer, optional): How many reviews to skip: 0 for the first page, then the next_offset of the previous answer.

## Output

- `total` (integer, required): The number of written reviews of the product.
- `offset` (integer, required)
- `reviews` (array, required)
- `product_id` (string, required)
- `model` (string | null, optional)
- `rating` (number | null, optional): The average star rating of the written reviews, out of 5.
- `next_offset` (integer | null, optional): The offset of the next page, or null after the last page.
- `product_url` (string, optional)
- `product_title` (string | null, optional)

## FAQ

### What does "Get Electronic Express product reviews" do?

Read the written reviews of one Electronic Express product, 30 at a time, from its catalog id or its URL (as search-products and get-product return them), in the site's default order (most relevant first). Returns the total number of reviews, the average rating, and for each review its rating, title, text, author nickname, date, whether the author recommends the product, helpful votes, badges, the brand that syndicated it, photos and the brand's replies. Pass next_offset back as offset for the next page; it is null after the last page. A product with no written review returns an empty list.

### How do I automatically get Electronic Express product reviews on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product-reviews

### Is there a electronicexpress.com API to get Electronic Express product reviews?

You do not need one. "Get Electronic Express product reviews" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Optional: id, url, offset.

### What does it return?

It returns model, total, offset, rating, reviews, product_id, next_offset, product_url, product_title.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It only reads. It looks things up on electronicexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/get-product-reviews
