# Get RadioShack product

Automatically get RadioShack product on radioshack.com. Read one RadioShack product from its URL (as search-products and list_deals return it): product id, SKU, title, brand, price, the MSRP or regular price it is compared to and the discount percent, the badge (such as "50% OFF"), the stock label and whether it can be added to the cart, the rating and review count when it has reviews, the pictures, the description and the specifications table. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US.

- Site: radioshack.com
- Address: `reduck/radioshack.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/get-product
```

## Input

- `url` (string, required): The product's radioshack.com URL (ending in /p), as search-products and list_deals return it.

## Output

- `id` (string, required)
- `url` (string, required)
- `images` (array, required)
- `specifications` (array, required)
- `sku` (string | null, optional)
- `badge` (string | null, optional): The picture's badge as the site writes it, such as 50% OFF or BACK IN STOCK.
- `brand` (string | null, optional)
- `price` (number | null, optional): US dollars.
- `stock` (string | null, optional): The stock label as the page writes it.
- `title` (string | null, optional)
- `rating` (number | null, optional): Out of 5; null when the product has no review.
- `currency` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `review_count` (integer | null, optional)
- `can_add_to_cart` (boolean, optional)
- `discount_percent` (number | null, optional): The percent the page shows next to the price.
- `list_price_label` (string | null, optional): As the page writes it, such as MSRP.

## FAQ

### What does "Get RadioShack product" do?

Read one RadioShack product from its URL (as search-products and list_deals return it): product id, SKU, title, brand, price, the MSRP or regular price it is compared to and the discount percent, the badge (such as "50% OFF"), the stock label and whether it can be added to the cart, the rating and review count when it has reviews, the pictures, the description and the specifications table. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US.

### How do I automatically get RadioShack product on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/get-product

### Is there a radioshack.com API to get RadioShack product?

You do not need one. "Get RadioShack product" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, badge, brand, price, stock, title, images, rating, currency, in_stock, image_url, list_price, description, review_count, specifications, can_add_to_cart, discount_percent, list_price_label.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It only reads. It looks things up on radioshack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/get-product
