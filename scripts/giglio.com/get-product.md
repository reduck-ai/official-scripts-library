# Get GIGLIO.COM product

Automatically get GIGLIO.COM product on giglio.com. Read one GIGLIO.COM product page (Italian store, prices in euros) from its URL, as Search GIGLIO.COM products returns it (the cSel parameter picks the colour). Returns url, product_id, brand, name, price, list_price and discount when the page shows a reduced price, currency, images of the selected colour, colours (name, url, available), sizes (label, price, stock line such as "Ultimo disponibile"), availability (the stock line the sizes share, else null), in_stock, description, breadcrumb and sku. GIGLIO.COM shows no rating, reviews, condition or delivery line on its product pages: these fields are null. A product page that no longer exists fails with cause "not_found".

- Site: giglio.com
- Address: `reduck/giglio.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/giglio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/giglio.com/get-product
```

## Input

- `url` (string, required): A giglio.com product page, e.g. https://www.giglio.com/it-it/abbigliamento-donna_cappotto-beatrice-brandini-style6.html?cSel=067

## Output

- `url` (string, required)
- `name` (string | null, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get GIGLIO.COM product" do?

Read one GIGLIO.COM product page (Italian store, prices in euros) from its URL, as Search GIGLIO.COM products returns it (the cSel parameter picks the colour). Returns url, product_id, brand, name, price, list_price and discount when the page shows a reduced price, currency, images of the selected colour, colours (name, url, available), sizes (label, price, stock line such as "Ultimo disponibile"), availability (the stock line the sizes share, else null), in_stock, description, breadcrumb and sku. GIGLIO.COM shows no rating, reviews, condition or delivery line on its product pages: these fields are null. A product page that no longer exists fails with cause "not_found".

### How do I automatically get GIGLIO.COM product on giglio.com?

Ask an AI agent connected to Reduck to run reduck/giglio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/get-product

### Is there a giglio.com API to get GIGLIO.COM product?

You do not need one. "Get GIGLIO.COM product" drives the real giglio.com pages in a browser, so it works whether or not giglio.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, brand, color, price, sizes, colors, images, rating, currency, delivery, discount, in_stock, condition, breadcrumb, list_price, price_text, product_id, description, availability, review_count, shipping_price.

### Do I need to be logged in to giglio.com?

No. It only uses pages of giglio.com that are reachable without signing in.

### Does it change anything on giglio.com, or only read data?

It only reads. It looks things up on giglio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/giglio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/giglio.com/get-product
