# List the cart of the Acer US store

Automatically list the cart of the Acer US store on acer.com. List the items in the cart of this browser in the Acer US store (store.acer.com/en-us), signed out: each line's cart item id (which remove_from_cart takes), part number, product id, title, URL, image, quantity, unit price, and the price, regular price and line subtotal as the cart shows them; plus the item count, subtotal and currency. An empty cart returns items empty.

- Site: acer.com
- Address: `reduck/acer.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `item_count` (number | null, optional)

## FAQ

### What does "List the cart of the Acer US store" do?

List the items in the cart of this browser in the Acer US store (store.acer.com/en-us), signed out: each line's cart item id (which remove_from_cart takes), part number, product id, title, URL, image, quantity, unit price, and the price, regular price and line subtotal as the cart shows them; plus the item count, subtotal and currency. An empty cart returns items empty.

### How do I automatically list the cart of the Acer US store on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/list_cart_items

### Is there a acer.com API to list the cart of the Acer US store?

You do not need one. "List the cart of the Acer US store" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, item_count.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/list_cart_items
