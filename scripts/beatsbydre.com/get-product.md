# Get Beats by Dre US product

Automatically get Beats by Dre US product on beatsbydre.com. Read one product of Beats by Dre's US site (www.beatsbydre.com) from its URL (as list_deals and search-products return it, e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34; the sku picks the color). Returns the fields of its page data: name, description, color, SKU, price and price before the discount in USD when the page shows one, availability, picture, page URL and breadcrumb. A URL that is not a product page of the site fails with a user error.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product
```

## Input

- `url` (string, required): Product page on www.beatsbydre.com, e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34.

## Output

- `sku` (string | null, required)
- `url` (string, required): The product page the site names for this color.
- `name` (string | null, required)
- `price` (number | null, required): In USD.
- `color` (string | null, optional)
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): In USD; null when not reduced.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): As the page's data states it, e.g. InStock.

## FAQ

### What does "Get Beats by Dre US product" do?

Read one product of Beats by Dre's US site (www.beatsbydre.com) from its URL (as list_deals and search-products return it, e.g. https://www.beatsbydre.com/headphones/beats-360?sku=MJE34; the sku picks the color). Returns the fields of its page data: name, description, color, SKU, price and price before the discount in USD when the page shows one, availability, picture, page URL and breadcrumb. A URL that is not a product page of the site fails with a user error.

### How do I automatically get Beats by Dre US product on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product

### Is there a beatsbydre.com API to get Beats by Dre US product?

You do not need one. "Get Beats by Dre US product" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, color, price, currency, in_stock, image_url, breadcrumb, list_price, price_text, description, availability.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/get-product
