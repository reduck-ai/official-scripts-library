# Get Meta Store product

Automatically get Meta Store product on meta.com. Read one product of the Meta Store (meta.com, US) from its URL, as Search Meta Store products gives it: name, price in US dollars, stock, condition, delivery price, pictures, SKU, GTIN, brand and description, as the store's product data gives them for the product the page opens on. When one link covers several sizes or colors, that is the one the page has selected, for example the Standard size of a pair of glasses. Run it from a browser in the US: elsewhere meta.com opens the store of that country, and the run fails with an error that says which one. Works on the pages of accessories and AI glasses; the landing pages of headsets and refurbished units are not read yet and fail. The store shows no ratings or reviews: rating and review_count are null. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: meta.com
- Address: `reduck/meta.com/get-product`
- Updated: 2026-12-16 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/meta.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/meta.com/get-product
```

## Input

- `url` (string, required): The product's page on www.meta.com, for example https://www.meta.com/ai-glasses/accessories/ray-ban-meta-gen-3-charging-case/ (from Search Meta Store products).

## Output

- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the store shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the estimated date is read from the shopper's ZIP code, which this script does not set.
- `condition` (string | null, required): The store's condition of the offer, for example NewCondition or RefurbishedCondition.
- `availability` (string | null, required): The store's stock state for the offer, for example InStock or OutOfStock.
- `review_count` (integer | null, required): Null: the store shows no reviews.
- `shipping_price` (number | null, required): 0 when the store gives free delivery for the offer.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Meta Store product" do?

Read one product of the Meta Store (meta.com, US) from its URL, as Search Meta Store products gives it: name, price in US dollars, stock, condition, delivery price, pictures, SKU, GTIN, brand and description, as the store's product data gives them for the product the page opens on. When one link covers several sizes or colors, that is the one the page has selected, for example the Standard size of a pair of glasses. Run it from a browser in the US: elsewhere meta.com opens the store of that country, and the run fails with an error that says which one. Works on the pages of accessories and AI glasses; the landing pages of headsets and refurbished units are not read yet and fail. The store shows no ratings or reviews: rating and review_count are null. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Meta Store product on meta.com?

Ask an AI agent connected to Reduck to run reduck/meta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/get-product

### Is there a meta.com API to get Meta Store product?

You do not need one. "Get Meta Store product" drives the real meta.com pages in a browser, so it works whether or not meta.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, gtin, name, brand, price, images, rating, currency, delivery, condition, description, availability, review_count, shipping_price.

### Do I need to be logged in to meta.com?

No. It only uses pages of meta.com that are reachable without signing in.

### Does it change anything on meta.com, or only read data?

It only reads. It looks things up on meta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/meta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/meta.com/get-product
