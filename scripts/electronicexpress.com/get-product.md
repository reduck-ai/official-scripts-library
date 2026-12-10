# Get Electronic Express product

Automatically get Electronic Express product on electronicexpress.com. Read one Electronic Express product from its catalog id or its URL (as search-products and list_deals return them). Returns the id, URL, brand, title, model, price, the price before the discount and whether it is on sale, the stock label, the rating and review count, the pictures, the description as text, the options (such as Color) with the catalog id of each choice, and the category path.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product
```

## Input

- `id` (string, optional): The number after /catalog/ in a product URL, as search-products returns it. Use it or url.
- `url` (string, optional): The product's electronicexpress.com URL (/catalog/<id>/...). Use it or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `images` (array, required)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): US dollars.
- `stock` (string | null, optional): The stock label as the site writes it.
- `title` (string | null, optional)
- `rating` (number | null, optional)
- `on_sale` (boolean | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The regular price the page strikes through when the item is on sale.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get Electronic Express product" do?

Read one Electronic Express product from its catalog id or its URL (as search-products and list_deals return them). Returns the id, URL, brand, title, model, price, the price before the discount and whether it is on sale, the stock label, the rating and review count, the pictures, the description as text, the options (such as Color) with the catalog id of each choice, and the category path.

### How do I automatically get Electronic Express product on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product

### Is there a electronicexpress.com API to get Electronic Express product?

You do not need one. "Get Electronic Express product" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, brand, model, price, stock, title, images, rating, on_sale, options, currency, in_stock, image_url, categories, list_price, price_text, description, review_count.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It only reads. It looks things up on electronicexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/get-product
