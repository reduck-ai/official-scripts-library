# Add Framework US product to bag

Automatically add Framework US product to bag on frame.work. Put one product of the Framework US store (frame.work) in the bag, without signing in: the variant named by ?v=<SKU> in its URL (as search-products and get-product return it), with a quantity. Returns the bag line of that item after the add (name, link, quantity, line total) and the bag's item count, subtotal, estimated tax and total. Fails with a UserError when the product cannot be added now (out of stock, register interest), when the quantity is above what the page allows (9 at most), or when the URL is not a product of the store. Adding a variant that is already in the bag raises the quantity of its line. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store. The bag lives in the browser's cookies, so the cart scripts must run in the same browser to see it.

- Site: frame.work
- Address: `reduck/frame.work/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/add_to_cart
```

## Input

- `url` (string, required): The product page on frame.work, with the variant as ?v=<SKU>, e.g. https://frame.work/products/keyboard?v=FRANRH00A1 (the url of search-products, or a value's SKU from get-product options). Without ?v= the page's default variant is added.
- `quantity` (integer, optional): How many to add. The page allows at most 9.

## Output

- `sku` (string, required): The variant added.
- `line` (object | null, required): The bag line of the item after the add; null when the bag shows no line with its name.
- `total` (number | null, required)
- `currency` (string, required)
- `subtotal` (number | null, required)
- `cart_count` (integer, required): Sum of the quantities of the bag lines.
- `estimated_tax` (number | null, required)
- `quantity_added` (integer, required)

## FAQ

### What does "Add Framework US product to bag" do?

Put one product of the Framework US store (frame.work) in the bag, without signing in: the variant named by ?v=<SKU> in its URL (as search-products and get-product return it), with a quantity. Returns the bag line of that item after the add (name, link, quantity, line total) and the bag's item count, subtotal, estimated tax and total. Fails with a UserError when the product cannot be added now (out of stock, register interest), when the quantity is above what the page allows (9 at most), or when the URL is not a product of the store. Adding a variant that is already in the bag raises the quantity of its line. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store. The bag lives in the browser's cookies, so the cart scripts must run in the same browser to see it.

### How do I automatically add Framework US product to bag on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/add_to_cart

### Is there a frame.work API to add Framework US product to bag?

You do not need one. "Add Framework US product to bag" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns sku, line, total, currency, subtotal, cart_count, estimated_tax, quantity_added.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It makes changes on frame.work, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/add_to_cart
