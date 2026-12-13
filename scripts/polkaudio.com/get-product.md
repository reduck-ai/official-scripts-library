# Get Polk Audio product

Automatically get Polk Audio product on polkaudio.com. Read one product of the Polk Audio US store (polkaudio.com/en-us) from its URL or its id (the number in its URL, for example 300029): name, tagline, description, SKU of the variant shown, price and MSRP before a discount in USD with the labels the page shows, badge (for example "Sale"), availability ("In Stock", "Out of Stock"), condition, the options of the product (colour, quality) with the value selected and the values out of stock, the images, the specifications, the rating, the review count, the star distribution and the first page of reviews (5) as the page shows them. Pass options (for example {"color": "Black"}) to read another variant, with the value ids from options. An id that opens no product page is refused.

- Site: polkaudio.com
- Address: `reduck/polkaudio.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/polkaudio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product
```

## Input

- `url` (string, optional): The URL of a product page of polkaudio.com/en-us, as search-products and list_deals return it. Give url or product_id.
- `options` (object, optional): The variant to read, as option id to value id from options of an earlier call, for example {"color": "Black"}. Omit for the variant the page shows first.
- `product_id` (string, optional): The id of the product, the number at the end of its URL, for example 300029. Refurbished items (ids ending in -refurbished) open only by their url.

## Output

- `url` (string, required)
- `name` (string, required)
- `images` (array, required)
- `options` (array, required)
- `reviews` (array, required): The first page of reviews the page shows, in its order.
- `product_id` (string, required)
- `specifications` (array, required)
- `sku` (string | null, optional): The id of the variant shown.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated it.
- `tagline` (string | null, optional)
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional): From the page's product data. Null when it states nothing.
- `condition` (string | null, optional): As the page's product data states it, for example NewCondition.
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_text` (string | null, optional): For example $799 / pair.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example In Stock or Out of Stock.
- `review_count` (integer | null, optional)
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional)
- `star_distribution` (object | null, optional): The number of reviews for each score, 1 to 5.

## FAQ

### What does "Get Polk Audio product" do?

Read one product of the Polk Audio US store (polkaudio.com/en-us) from its URL or its id (the number in its URL, for example 300029): name, tagline, description, SKU of the variant shown, price and MSRP before a discount in USD with the labels the page shows, badge (for example "Sale"), availability ("In Stock", "Out of Stock"), condition, the options of the product (colour, quality) with the value selected and the values out of stock, the images, the specifications, the rating, the review count, the star distribution and the first page of reviews (5) as the page shows them. Pass options (for example {"color": "Black"}) to read another variant, with the value ids from options. An id that opens no product page is refused.

### How do I automatically get Polk Audio product on polkaudio.com?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product

### Is there a polkaudio.com API to get Polk Audio product?

You do not need one. "Get Polk Audio product" drives the real polkaudio.com pages in a browser, so it works whether or not polkaudio.com offers an API for this.

### What information do I need to provide?

Optional: url, options, product_id.

### What does it return?

It returns sku, url, name, badge, brand, price, images, rating, options, reviews, tagline, currency, in_stock, condition, list_price, price_text, product_id, description, availability, review_count, specifications, list_price_text, list_price_label, star_distribution.

### Do I need to be logged in to polkaudio.com?

No. It only uses pages of polkaudio.com that are reachable without signing in.

### Does it change anything on polkaudio.com, or only read data?

It only reads. It looks things up on polkaudio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/polkaudio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/polkaudio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/polkaudio.com/get-product
