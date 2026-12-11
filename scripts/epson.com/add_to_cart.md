# Add an Epson US product to the cart

Automatically add an Epson US product to the cart on epson.com. Put one product of the Epson US store (epson.com) in the browser's cart, from its product page URL or its SKU, with a quantity. Works without signing in (a guest cart). Returns the store's answer: SKU, name, the quantity added, the units of that SKU now in the cart, its unit price, the cart total and cart id, and the number of items the cart icon shows. A quantity the store refuses (stock or limit) is refused with the store's message. Paper SKUs, sold from a family table page (/m/), are not supported: pass a product page (/p/).

- Site: epson.com
- Address: `reduck/epson.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/add_to_cart
```

## Input

- `sku` (string, optional): The Epson product code (for example B11B267201). Used when url is not given.
- `url` (string, optional): The product page on epson.com (…/p/<SKU>), as url in get-product or search-products.
- `quantity` (integer, optional)

## Output

- `sku` (string, required)
- `cart_quantity` (integer, required): The units of this SKU in the cart after the add, as the store states them (more than quantity_requested when the cart already held some).
- `quantity_requested` (integer, required): The quantity sent to the store, which accepted it.
- `name` (string | null, optional)
- `cart_id` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer | null, optional): The count the cart icon shows after the add; null when the icon did not update.
- `cart_total` (number | null, optional): The total of the cart after the add, after discounts, as the store states it.
- `unit_price` (number | null, optional): The unit price the store states for the line, before discounts.
- `product_url` (string, optional)

## FAQ

### What does "Add an Epson US product to the cart" do?

Put one product of the Epson US store (epson.com) in the browser's cart, from its product page URL or its SKU, with a quantity. Works without signing in (a guest cart). Returns the store's answer: SKU, name, the quantity added, the units of that SKU now in the cart, its unit price, the cart total and cart id, and the number of items the cart icon shows. A quantity the store refuses (stock or limit) is refused with the store's message. Paper SKUs, sold from a family table page (/m/), are not supported: pass a product page (/p/).

### How do I automatically add an Epson US product to the cart on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/add_to_cart

### Is there a epson.com API to add an Epson US product to the cart?

You do not need one. "Add an Epson US product to the cart" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity.

### What does it return?

It returns sku, name, cart_id, currency, cart_count, cart_total, unit_price, product_url, cart_quantity, quantity_requested.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It makes changes on epson.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/add_to_cart
