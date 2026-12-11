# List HSN bag items

Automatically list HSN bag items on hsn.com. List the items in this browser's HSN guest bag: each line with its line id, product id and link, item number, title, the option chosen (color, size), price in USD, quantity, picture, shipping note and whether it is sold out, plus the bag's item count, subtotal, shipping and handling, and order total before tax. HSN puts each unit added on a line of its own. An empty bag returns no items. The bag belongs to the browser: run it in the same managed US browser session (browser "cloud", country "US") as Add to HSN bag to see what it added.

- Site: hsn.com
- Address: `reduck/hsn.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The bag's lines, in the page's order.
- `item_count` (integer, required): The count the bag's heading gives.
- `bag_url` (string, optional)
- `subtotal` (object | null, optional)
- `order_total` (object | null, optional)
- `shipping_handling` (object | null, optional)

## FAQ

### What does "List HSN bag items" do?

List the items in this browser's HSN guest bag: each line with its line id, product id and link, item number, title, the option chosen (color, size), price in USD, quantity, picture, shipping note and whether it is sold out, plus the bag's item count, subtotal, shipping and handling, and order total before tax. HSN puts each unit added on a line of its own. An empty bag returns no items. The bag belongs to the browser: run it in the same managed US browser session (browser "cloud", country "US") as Add to HSN bag to see what it added.

### How do I automatically list HSN bag items on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_cart_items

### Is there a hsn.com API to list HSN bag items?

You do not need one. "List HSN bag items" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, bag_url, subtotal, item_count, order_total, shipping_handling.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It only reads. It looks things up on hsn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/list_cart_items
