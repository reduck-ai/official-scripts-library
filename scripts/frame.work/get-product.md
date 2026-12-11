# Get Framework US product

Automatically get Framework US product on frame.work. Read one product of the Framework US store (frame.work) from its page URL, as search-products and list_deals return it (with ?v=<SKU> for a variant). Returns the SKU of the variant shown, name, brand, description, price in USD as the page shows it, stock status and the page's shipping or stock message, pictures, breadcrumb, the variant picker (each value with its SKU, price and stock), the Specs lines and the page's other information sections. Framework product pages show no ratings or reviews. Fails with a UserError when the URL is not a product of the store or names a SKU the product does not have. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

- Site: frame.work
- Address: `reduck/frame.work/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/get-product
```

## Input

- `url` (string, required): The product page on frame.work, e.g. https://frame.work/products/keyboard?v=FRANBKEN07: the url of an item of search-products or list_deals. ?v=<SKU> selects a variant; without it the page shows its default variant.

## Output

- `sku` (string | null, required): SKU of the variant the page shows.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price of the variant shown, in currency. Null when the page shows no price.
- `specs` (array, required): The lines of the Specs section. Empty when the page has none.
- `badges` (array, required): Labels the page shows on the product, e.g. Pre-order. Empty when none.
- `images` (array, required): Every picture of the product, main one first.
- `options` (array, required): The variant picker: each dimension with its values in page order. Empty when the product has one variant.
- `currency` (string | null, required): ISO 4217 code: USD on the US store.
- `sections` (object, required): The other folding sections of the page (e.g. Additional Information), by title, with their text.
- `image_url` (string | null, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through price of the purchase box, null when the page shows none.
- `price_text` (string | null, required): The price as the purchase box writes it.
- `description` (string | null, required)
- `availability` (string | null, required): schema.org availability of the variant shown, e.g. InStock, OutOfStock, PreOrder. Null when the page gives none.
- `requested_url` (string, required): The url passed in by the caller.
- `compatible_with` (array, required): The Compatible with table: each Framework product with its generations, crossed out ones marked not compatible. Empty when the page has none.
- `availability_text` (string | null, required): The shipping or stock message of the purchase box, e.g. "Ships within 5 business days".

## FAQ

### What does "Get Framework US product" do?

Read one product of the Framework US store (frame.work) from its page URL, as search-products and list_deals return it (with ?v=<SKU> for a variant). Returns the SKU of the variant shown, name, brand, description, price in USD as the page shows it, stock status and the page's shipping or stock message, pictures, breadcrumb, the variant picker (each value with its SKU, price and stock), the Specs lines and the page's other information sections. Framework product pages show no ratings or reviews. Fails with a UserError when the URL is not a product of the store or names a SKU the product does not have. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

### How do I automatically get Framework US product on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/get-product

### Is there a frame.work API to get Framework US product?

You do not need one. "Get Framework US product" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, brand, price, specs, badges, images, options, currency, sections, image_url, breadcrumb, list_price, price_text, description, availability, requested_url, compatible_with, availability_text.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It only reads. It looks things up on frame.work and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/get-product
