# Get Acer US store product

Automatically get Acer US store product on acer.com. Read one product of the Acer US store (store.acer.com/en-us) from its URL or its part number (sku), as the store's search shows it: product id, part number, title, URL, image, price and regular price with the text the store shows, discount label and stock status. A part number or URL the store does not find is refused. Specifications, gallery and reviews are not returned.

- Site: acer.com
- Address: `reduck/acer.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product
```

## Input

- `sku` (string, optional): The product's part number, for example UM.HX2AA.201 (sku of search-products). Give url or sku.
- `url` (string, optional): The product page URL on store.acer.com/en-us, for example the url of a search-products item.

## Output

- `url` (string, required)
- `sku` (string | null, optional)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `currency` (string | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `availability` (string | null, optional)
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Acer US store product" do?

Read one product of the Acer US store (store.acer.com/en-us) from its URL or its part number (sku), as the store's search shows it: product id, part number, title, URL, image, price and regular price with the text the store shows, discount label and stock status. A part number or URL the store does not find is refused. Specifications, gallery and reviews are not returned.

### How do I automatically get Acer US store product on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product

### Is there a acer.com API to get Acer US store product?

You do not need one. "Get Acer US store product" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, price, title, currency, image_url, list_price, price_text, product_id, availability, discount_label, list_price_text.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/get-product
