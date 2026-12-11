# List Framework US bag items

Automatically list Framework US bag items on frame.work. List the items in the bag of the Framework US store, without signing in: each line with its line id (what remove_from_cart takes), name (product, then variant), product link, picture, quantity, the most the line allows, and the amount the bag shows for the line; plus the bag's subtotal, estimated tax, total and shipping note. An empty bag returns an empty list. The bag lives in the browser's cookies: run it in the same browser as add_to_cart to see what it added. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

- Site: frame.work
- Address: `reduck/frame.work/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The bag lines in page order. Empty when the bag is empty.
- `total` (number | null, required)
- `currency` (string, required)
- `shipping` (string | null, required): The shipping row as the bag writes it, e.g. Calculated at checkout.
- `subtotal` (number | null, required)
- `item_count` (integer, required): Sum of the line quantities.
- `estimated_tax` (number | null, required)

## FAQ

### What does "List Framework US bag items" do?

List the items in the bag of the Framework US store, without signing in: each line with its line id (what remove_from_cart takes), name (product, then variant), product link, picture, quantity, the most the line allows, and the amount the bag shows for the line; plus the bag's subtotal, estimated tax, total and shipping note. An empty bag returns an empty list. The bag lives in the browser's cookies: run it in the same browser as add_to_cart to see what it added. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

### How do I automatically list Framework US bag items on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/list_cart_items

### Is there a frame.work API to list Framework US bag items?

You do not need one. "List Framework US bag items" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, shipping, subtotal, item_count, estimated_tax.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It only reads. It looks things up on frame.work and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/list_cart_items
