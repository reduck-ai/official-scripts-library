# Get Denon product

Automatically get Denon product on denon.com. Read one product of the Denon US store (denon.com/en-us) from its URL or its product id (for example 300609 or 300609-refurbished): name, tagline, description, price and the MSRP it is reduced from, badge ("Sale", "Refurbished", "Archived"), availability as the page writes it, whether it can be added to the cart, colors with their stock, images, every specification by group, breadcrumbs, and its reviews as the page shows them: average rating, review count, star distribution and the first page of reviews (5). An archived product has no price.

- Site: denon.com
- Address: `reduck/denon.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product
```

## Input

- `id` (string, optional): The Denon product id, as search-products and list_deals return it, for example 300609, 300609-refurbished or BN1031-SF. Give url or id.
- `url` (string, optional): The product page, as search-products and list_deals return it (https://www.denon.com/en-us/product/...). Give url or id.

## Output

- `id` (string | null, required)
- `sku` (string, required): The variant the page shows, for example 300609-01-00-101.
- `url` (string, required)
- `price` (number | null, required): Null when the page shows no price (an archived product).
- `title` (string | null, required)
- `colors` (array, required)
- `images` (array, required)
- `reviews` (array, required): The first page of reviews the page shows (5, in the page's order).
- `currency` (string | null, required): USD.
- `specifications` (array, required)
- `rating` (number | null, optional): Average stars out of 5, as the page shows it (one decimal). Null when the page loads no reviews widget.
- `tagline` (string | null, optional)
- `deal_label` (string | null, optional): As the store writes it: Sale, New, Refurbished, Archived; null when none.
- `list_price` (number | null, optional): The MSRP it is reduced from, when the page shows one.
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example "In Stock" or "Limited Stock"; null when the page shows none.
- `review_count` (integer | null, optional)
- `can_add_to_cart` (boolean, optional)
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional): For example MSRP.
- `rating_distribution` (object | null, optional): Number of reviews for each star count, keys 1 to 5.

## FAQ

### What does "Get Denon product" do?

Read one product of the Denon US store (denon.com/en-us) from its URL or its product id (for example 300609 or 300609-refurbished): name, tagline, description, price and the MSRP it is reduced from, badge ("Sale", "Refurbished", "Archived"), availability as the page writes it, whether it can be added to the cart, colors with their stock, images, every specification by group, breadcrumbs, and its reviews as the page shows them: average rating, review count, star distribution and the first page of reviews (5). An archived product has no price.

### How do I automatically get Denon product on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product

### Is there a denon.com API to get Denon product?

You do not need one. "Get Denon product" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, price, title, colors, images, rating, reviews, tagline, currency, deal_label, list_price, price_text, breadcrumbs, description, availability, review_count, specifications, can_add_to_cart, list_price_text, list_price_label, rating_distribution.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/get-product
