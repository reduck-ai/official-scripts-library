# Get Motorola US product

Automatically get Motorola US product on motorola.com. Read one product of Motorola's US store (motorola.com/us) from its URL (as search-products and list_deals return it, with pn for the variant): its name, brand, category, part number (sku), model id, description, price and currency, stock, condition, pictures, the average rating and review count, and the customer reviews its page holds. A URL that is not a Motorola US product page fails with a clear error.

- Site: motorola.com
- Address: `reduck/motorola.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product
```

## Input

- `url` (string, required): A Motorola US product URL, e.g. https://www.motorola.com/us/en/p/phones/razr/razr-ultra/pmipmhn40ms?pn=PB770067US (pn picks the variant).

## Output

- `url` (string, required)
- `title` (string | null, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page sells this variant at.
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5.
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `model_id` (string | null, optional): The site's mpn (subseries).
- `condition` (string | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Null when not above the price.
- `description` (string | null, optional)
- `save_amount` (number | null, optional): As the site gives it.
- `availability` (string | null, optional): As the page states it, e.g. InStock.
- `review_count` (integer | null, optional)
- `save_percent` (number | null, optional): As the site gives it.

## FAQ

### What does "Get Motorola US product" do?

Read one product of Motorola's US store (motorola.com/us) from its URL (as search-products and list_deals return it, with pn for the variant): its name, brand, category, part number (sku), model id, description, price and currency, stock, condition, pictures, the average rating and review count, and the customer reviews its page holds. A URL that is not a Motorola US product page fails with a clear error.

### How do I automatically get Motorola US product on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product

### Is there a motorola.com API to get Motorola US product?

You do not need one. "Get Motorola US product" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, brand, price, title, images, rating, reviews, category, currency, model_id, condition, image_url, list_price, description, save_amount, availability, review_count, save_percent.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It only reads. It looks things up on motorola.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/get-product
