# Get an MSI US store product

Automatically get an MSI US store product on msi.com. Read one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) from its URL or its product id (as search-products and list_deals return them): product id, title, description, feature list, price and regular price with the text the page shows, the deal label, the stock status as the page writes it and whether it can be added to the cart, the purchase options (bundles) with their choices, the rating and review count, the dimension list, and the picture gallery. A product id or URL the store does not have is refused.

- Site: msi.com
- Address: `reduck/msi.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product
```

## Input

- `url` (string, optional): The product page on us-store.msi.com, for example the url of a search-products item. Give url or product_id.
- `product_id` (string, optional): The store's product id, for example 2663 (product_id of search-products or list_deals). Give url or product_id.

## Output

- `url` (string, required)
- `product_id` (string, required)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `features` (array, optional)
- `in_stock` (boolean | null, optional): true when the page offers Add to cart, false when it offers Notify me, null when it shows neither.
- `image_url` (string | null, optional)
- `deal_label` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get an MSI US store product" do?

Read one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) from its URL or its product id (as search-products and list_deals return them): product id, title, description, feature list, price and regular price with the text the page shows, the deal label, the stock status as the page writes it and whether it can be added to the cart, the purchase options (bundles) with their choices, the rating and review count, the dimension list, and the picture gallery. A product id or URL the store does not have is refused.

### How do I automatically get an MSI US store product on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product

### Is there a msi.com API to get an MSI US store product?

You do not need one. "Get an MSI US store product" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, price, title, images, rating, options, currency, features, in_stock, image_url, deal_label, list_price, price_text, product_id, description, availability, review_count, specifications, list_price_text.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It only reads. It looks things up on msi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/get-product
