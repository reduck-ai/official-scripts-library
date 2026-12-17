# Get System76 product

Automatically get System76 product on system76.com. Read one product of the System76 US store from its page URL (the url of search-products or list_deals): the store's product id, name, SKU, description, USD price, price before discount when the page strikes one (Was), stock status, pictures, breadcrumb and its options (each with its values and the selected one). Covers the store's product pages (parts, components, keyboards, merch). The configurator pages of laptops and desktops are not product pages: the script fails on them with a UserError. Fails with a UserError when the URL is not a page of the store or the product does not exist.

- Site: system76.com
- Address: `reduck/system76.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/get-product
```

## Input

- `url` (string, required): The product page on system76.com, e.g. https://system76.com/components/kaihl-box-jade-switches (the url of a search-products item).

## Output

- `id` (string, required)
- `sku` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the product with its selected options, in currency.
- `stock` (integer | null, required): The current stock count when the page shows one.
- `images` (array, required): The pictures of the gallery, main one first. Empty when the page shows only a placeholder.
- `options` (array, required)
- `currency` (string | null, required)
- `image_url` (string | null, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck (Was) or MSRP price the page shows; null when none.
- `price_text` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): schema.org availability, e.g. InStock, OutOfStock.
- `requested_url` (string, required)

## FAQ

### What does "Get System76 product" do?

Read one product of the System76 US store from its page URL (the url of search-products or list_deals): the store's product id, name, SKU, description, USD price, price before discount when the page strikes one (Was), stock status, pictures, breadcrumb and its options (each with its values and the selected one). Covers the store's product pages (parts, components, keyboards, merch). The configurator pages of laptops and desktops are not product pages: the script fails on them with a UserError. Fails with a UserError when the URL is not a page of the store or the product does not exist.

### How do I automatically get System76 product on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/get-product

### Is there a system76.com API to get System76 product?

You do not need one. "Get System76 product" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, price, stock, images, options, currency, image_url, breadcrumb, list_price, price_text, description, availability, requested_url.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It only reads. It looks things up on system76.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/get-product
