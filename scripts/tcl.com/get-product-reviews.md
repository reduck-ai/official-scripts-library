# Get TCL US store product reviews

Automatically get TCL US store product reviews on tcl.com. Read the customer reviews of one product of the TCL US online store (us.tcl.com), 8 per page in the store's own order (most relevant first), from the product's URL or handle and optionally one size by its variant id (reviews are filed per SKU). Each review has its id, star rating, title, text, reviewer nickname and location as published, date, whether the reviewer recommends the product, helpful and unhelpful votes, photos, the brand's reply, and whether it was syndicated from another site. Returns the total number of reviews and has_next_page; pass page to read the next ones. A product with no review returns an empty list.

- Site: tcl.com
- Address: `reduck/tcl.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product-reviews
```

## Input

- `url` (string, optional): The product's page on us.tcl.com, as get-product, list_deals and search-products return it. Give url or handle.
- `page` (integer, optional): Page of 8 reviews; has_next_page says when to stop.
- `handle` (string, optional): The last part of the product URL.
- `variant_id` (string, optional): A size of the product by its id from get-product's variants: the reviews of that SKU. Default: the size the store shows first.

## Output

- `url` (string, required)
- `page` (integer, required)
- `reviews` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `reviews_product_id` (string, required): The SKU the reviews are filed under.
- `page_size` (integer, optional)

## FAQ

### What does "Get TCL US store product reviews" do?

Read the customer reviews of one product of the TCL US online store (us.tcl.com), 8 per page in the store's own order (most relevant first), from the product's URL or handle and optionally one size by its variant id (reviews are filed per SKU). Each review has its id, star rating, title, text, reviewer nickname and location as published, date, whether the reviewer recommends the product, helpful and unhelpful votes, photos, the brand's reply, and whether it was syndicated from another site. Returns the total number of reviews and has_next_page; pass page to read the next ones. A product with no review returns an empty list.

### How do I automatically get TCL US store product reviews on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product-reviews

### Is there a tcl.com API to get TCL US store product reviews?

You do not need one. "Get TCL US store product reviews" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Optional: url, page, handle, variant_id.

### What does it return?

It returns url, page, reviews, page_size, has_next_page, total_results, reviews_product_id.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It only reads. It looks things up on tcl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/get-product-reviews
