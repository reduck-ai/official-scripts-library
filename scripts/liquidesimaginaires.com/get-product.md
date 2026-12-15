# Get Liquides Imaginaires product

Automatically get Liquides Imaginaires product on liquidesimaginaires.com. Read one product of Liquides Imaginaires (US store, prices in US dollars) from its URL or handle, optionally with a size by its variant id: name, olfactory family, price of the selected size and the price before a discount when one is shown, every size with its price and whether it can be bought, pictures, the delivery and service lines the page shows (free shipping, samples, returns), description, notes (top, heart, base), composition and the shop categories it belongs to. The site shows no rating and no review, so rating and review_count are null. A product that does not exist is refused with cause not_found.

- Site: liquidesimaginaires.com
- Address: `reduck/liquidesimaginaires.com/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/liquidesimaginaires.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/get-product
```

## Input

- `url` (string, optional): The product page, e.g. https://www.liquidesimaginaires.com/products/blanche-bete, or its handle (blanche-bete), as Search Liquides Imaginaires products returns them.
- `handle` (string, optional): The product's handle, e.g. blanche-bete. Give url or handle.
- `variant` (string, optional): A size by its variant id, from sizes. Omit for the size the page selects first.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the selected size.
- `handle` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The page shows no stock line: its delivery line ("Free Shipping"). in_stock says whether the selected size can be bought.
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says shipping is free.
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `notes` (array, optional)
- `sizes` (array, optional)
- `family` (string | null, optional)
- `vendor` (string | null, optional)
- `benefits` (array, optional)
- `in_stock` (boolean, optional): False when the page offers the selected size as out of stock.
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `selected_size` (string | null, optional)
- `selected_variant` (string | null, optional)

## FAQ

### What does "Get Liquides Imaginaires product" do?

Read one product of Liquides Imaginaires (US store, prices in US dollars) from its URL or handle, optionally with a size by its variant id: name, olfactory family, price of the selected size and the price before a discount when one is shown, every size with its price and whether it can be bought, pictures, the delivery and service lines the page shows (free shipping, samples, returns), description, notes (top, heart, base), composition and the shop categories it belongs to. The site shows no rating and no review, so rating and review_count are null. A product that does not exist is refused with cause not_found.

### How do I automatically get Liquides Imaginaires product on liquidesimaginaires.com?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/get-product

### Is there a liquidesimaginaires.com API to get Liquides Imaginaires product?

You do not need one. "Get Liquides Imaginaires product" drives the real liquidesimaginaires.com pages in a browser, so it works whether or not liquidesimaginaires.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, variant.

### What does it return?

It returns id, sku, url, name, notes, price, sizes, family, handle, images, rating, vendor, benefits, currency, delivery, in_stock, condition, categories, list_price, price_text, composition, description, availability, review_count, selected_size, shipping_price, selected_variant.

### Do I need to be logged in to liquidesimaginaires.com?

No. It only uses pages of liquidesimaginaires.com that are reachable without signing in.

### Does it change anything on liquidesimaginaires.com, or only read data?

It only reads. It looks things up on liquidesimaginaires.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/liquidesimaginaires.com/get-product
