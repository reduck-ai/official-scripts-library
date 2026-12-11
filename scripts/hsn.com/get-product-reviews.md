# Get HSN product reviews

Automatically get HSN product reviews on hsn.com. Get the reviews of one HSN product, 12 at a time, in one of the sorts the site offers (most relevant, most helpful, rating high to low or low to high, oldest or newest first). Each review has its id, title, rating, text, author nickname, when it was posted as the page writes it, its badges (such as Incentivized Review or Verified Purchaser), and the note of a review first posted on another site. Returns the total number of reviews and the offset of the next page (pass it as offset, with the same sort, to continue; null on the last page). Deep pages take longer, as the site loads its reviews 30 at a time. A product with no review returns an empty list. A product id that HSN does not have fails with an error that says so.

- Site: hsn.com
- Address: `reduck/hsn.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product-reviews
```

## Input

- `product` (string, required): The HSN product id (the number at the end of its URL, as hsn.com/search-products and hsn.com/get-product return it), or the product's URL https://www.hsn.com/products/<name>/<id>.
- `sort` (string, optional): The order of the reviews, as the site offers it: relevancy (Most Relevant), mostHelpful (Most Helpful), positive (Rating - High to Low), negative (Rating - Low to High), oldest (Date - Oldest to Newest), mostRecent (Date - Newest to Oldest).
- `offset` (integer, optional): How many reviews to skip: 0 for the first page, then the next_offset of the previous answer, with the same sort.

## Output

- `total` (integer, required): How many reviews the product has in all.
- `reviews` (array, required): Up to 12 reviews, in the order of the sort.
- `product_id` (string, required)
- `next_offset` (integer | null, required): The offset of the next page. Null when this page is the last one.
- `sort` (string, optional): The sort of this page.
- `offset` (integer, optional): The offset of this page.

## FAQ

### What does "Get HSN product reviews" do?

Get the reviews of one HSN product, 12 at a time, in one of the sorts the site offers (most relevant, most helpful, rating high to low or low to high, oldest or newest first). Each review has its id, title, rating, text, author nickname, when it was posted as the page writes it, its badges (such as Incentivized Review or Verified Purchaser), and the note of a review first posted on another site. Returns the total number of reviews and the offset of the next page (pass it as offset, with the same sort, to continue; null on the last page). Deep pages take longer, as the site loads its reviews 30 at a time. A product with no review returns an empty list. A product id that HSN does not have fails with an error that says so.

### How do I automatically get HSN product reviews on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product-reviews

### Is there a hsn.com API to get HSN product reviews?

You do not need one. "Get HSN product reviews" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: sort, offset.

### What does it return?

It returns sort, total, offset, reviews, product_id, next_offset.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It only reads. It looks things up on hsn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/get-product-reviews
