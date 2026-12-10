# Get Sony Electronics US product reviews

Automatically get Sony Electronics US product reviews on electronics.sony.com. Read the customer reviews of one product of Sony Electronics' US store (electronics.sony.com), from its URL or its product code (for example k65xr80m2), 8 per page in the order the store's Reviews & Questions tab shows them. Each review has its id, star rating, title, text, the reviewer's nickname and location as shown, date, whether the reviewer recommends the product, badges (for example verifiedPurchaser), helpful and not-helpful votes, the sub-ratings (picture quality, value…), photo links and Sony's replies. Returns the total review count; pass next_page back as page for the next 8, null on the last page. A product with no review returns an empty list. An unknown product code is refused.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product-reviews
```

## Input

- `id` (string, optional): The product code, for example k65xr80m2 (the id of search-products or get-product). Give url or id.
- `url` (string, optional): The product page, for example https://electronics.sony.com/tv-video/televisions/all-tvs/p/k65xr80m2.
- `page` (integer, optional): 0 for the first 8 reviews; next_page of the previous call for the next 8.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `next_page` (integer | null, required)
- `product_id` (string, required)
- `total_results` (integer, required)

## FAQ

### What does "Get Sony Electronics US product reviews" do?

Read the customer reviews of one product of Sony Electronics' US store (electronics.sony.com), from its URL or its product code (for example k65xr80m2), 8 per page in the order the store's Reviews & Questions tab shows them. Each review has its id, star rating, title, text, the reviewer's nickname and location as shown, date, whether the reviewer recommends the product, badges (for example verifiedPurchaser), helpful and not-helpful votes, the sub-ratings (picture quality, value…), photo links and Sony's replies. Returns the total review count; pass next_page back as page for the next 8, null on the last page. A product with no review returns an empty list. An unknown product code is refused.

### How do I automatically get Sony Electronics US product reviews on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product-reviews

### Is there a electronics.sony.com API to get Sony Electronics US product reviews?

You do not need one. "Get Sony Electronics US product reviews" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Optional: id, url, page.

### What does it return?

It returns url, page, reviews, next_page, product_id, total_results.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It only reads. It looks things up on electronics.sony.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/get-product-reviews
