# Get David Yurman product

Automatically get David Yurman product on davidyurman.com. Read one product of the David Yurman US store (davidyurman.com) from its URL or its product id: the id of the page it ends on, name as the page writes it, price of the selected variant and price before a discount when shown, currency, pictures, stock as the store's data gives it, style number, and the colours and sizes offered with the selected and unavailable ones. The store shows no ratings, reviews or delivery line on its product pages: those fields are null. A product that is gone fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: davidyurman.com
- Address: `reduck/davidyurman.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidyurman.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 883932261622), as search-products returns it. Used when url is not given.
- `url` (string, optional): The product page on davidyurman.com, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `sizes` (array, optional)
- `colors` (array, optional)
- `rating` (number | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `style_number` (string | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get David Yurman product" do?

Read one product of the David Yurman US store (davidyurman.com) from its URL or its product id: the id of the page it ends on, name as the page writes it, price of the selected variant and price before a discount when shown, currency, pictures, stock as the store's data gives it, style number, and the colours and sizes offered with the selected and unavailable ones. The store shows no ratings, reviews or delivery line on its product pages: those fields are null. A product that is gone fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get David Yurman product on davidyurman.com?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product

### Is there a davidyurman.com API to get David Yurman product?

You do not need one. "Get David Yurman product" drives the real davidyurman.com pages in a browser, so it works whether or not davidyurman.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, sizes, colors, images, rating, currency, delivery, in_stock, condition, list_price, price_text, availability, review_count, style_number, shipping_price.

### Do I need to be logged in to davidyurman.com?

No. It only uses pages of davidyurman.com that are reachable without signing in.

### Does it change anything on davidyurman.com, or only read data?

It only reads. It looks things up on davidyurman.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidyurman.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidyurman.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidyurman.com/get-product
