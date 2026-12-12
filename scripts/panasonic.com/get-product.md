# Get Panasonic product

Automatically get Panasonic product on panasonic.com. Read one product of the Panasonic US store (shop.panasonic.com) from its URL or its handle (the url or handle of list_deals and search-products): title, brand, category, description, pictures, the sale price and the regular price in US dollars as the page shows them, the discount badge and the promotion labels, whether it can be bought, its options (for example Color) and every variant with its model number (SKU), UPC, price, regular price, availability, units in stock as the store's page holds them, picture and URL, and the customer rating with its review count. The reviews themselves are read with get-product-reviews. A product URL the store does not have is refused.

- Site: panasonic.com
- Address: `reduck/panasonic.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/panasonic.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product
```

## Input

- `url` (string, optional): The product page, for example https://shop.panasonic.com/products/arc5-palm-shaver. Give url or handle.
- `handle` (string, optional): The product's handle, the last part of its URL, for example arc5-palm-shaver. Give url or handle.

## Output

- `url` (string, required)
- `title` (string, required)
- `handle` (string, required)
- `variants` (array, required)
- `id` (string | null, optional)
- `sku` (string | null, optional): The model number of the variant the page shows first.
- `brand` (string | null, optional)
- `price` (number | null, optional): The sale price the page shows, in USD (the first variant's).
- `images` (array, optional)
- `rating` (number | null, optional): Average customer rating out of 5; null when the product has no review.
- `options` (array, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `available` (boolean | null, optional): True when at least one variant can be bought.
- `list_price` (number | null, optional): The regular price the page shows struck through, in USD; null without a discount.
- `price_text` (string | null, optional)
- `deal_labels` (array, optional): For example Cyber Monday Deal.
- `description` (string | null, optional): The description text of the page.
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): For example Save 38%.

## FAQ

### What does "Get Panasonic product" do?

Read one product of the Panasonic US store (shop.panasonic.com) from its URL or its handle (the url or handle of list_deals and search-products): title, brand, category, description, pictures, the sale price and the regular price in US dollars as the page shows them, the discount badge and the promotion labels, whether it can be bought, its options (for example Color) and every variant with its model number (SKU), UPC, price, regular price, availability, units in stock as the store's page holds them, picture and URL, and the customer rating with its review count. The reviews themselves are read with get-product-reviews. A product URL the store does not have is refused.

### How do I automatically get Panasonic product on panasonic.com?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product

### Is there a panasonic.com API to get Panasonic product?

You do not need one. "Get Panasonic product" drives the real panasonic.com pages in a browser, so it works whether or not panasonic.com offers an API for this.

### What information do I need to provide?

Optional: url, handle.

### What does it return?

It returns id, sku, url, brand, price, title, handle, images, rating, options, category, currency, variants, available, list_price, price_text, deal_labels, description, review_count, discount_label.

### Do I need to be logged in to panasonic.com?

No. It only uses pages of panasonic.com that are reachable without signing in.

### Does it change anything on panasonic.com, or only read data?

It only reads. It looks things up on panasonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/panasonic.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/panasonic.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/panasonic.com/get-product
