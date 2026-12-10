# List the CSMobiles cart

Automatically list the CSMobiles cart on csmobiles.com. Lists the lines of the cart of the browser on csmobiles.com (a Spanish electronics shop, prices in EUR), signed out: for each line the product id, name, reference, EAN, brand, category, link, quantity, unit price, price before a discount, line total, stock state and picture, plus the item count, product subtotal, shipping, total and currency. An empty cart returns items empty.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_cart_items
```

## Input

It takes no input.

## Output

- `empty` (boolean, required): True when the cart holds nothing.
- `items` (array, required): The cart lines, in the cart's order.
- `total` (number | null, required): The total of the cart, VAT and shipping included.
- `currency` (string | null, required): Currency code of the cart (EUR).
- `shipping` (number | null, required): The shipping cost the cart shows.
- `subtotal` (number | null, required): The total of the products.
- `item_count` (integer, required): The number of items, every quantity counted.

## FAQ

### What does "List the CSMobiles cart" do?

Lists the lines of the cart of the browser on csmobiles.com (a Spanish electronics shop, prices in EUR), signed out: for each line the product id, name, reference, EAN, brand, category, link, quantity, unit price, price before a discount, line total, stock state and picture, plus the item count, product subtotal, shipping, total and currency. An empty cart returns items empty.

### How do I automatically list the CSMobiles cart on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_cart_items

### Is there a csmobiles.com API to list the CSMobiles cart?

You do not need one. "List the CSMobiles cart" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns empty, items, total, currency, shipping, subtotal, item_count.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It only reads. It looks things up on csmobiles.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/list_cart_items
