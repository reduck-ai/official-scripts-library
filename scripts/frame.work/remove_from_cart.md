# Remove item from Framework US bag

Automatically remove item from Framework US bag on frame.work. Remove one line from the bag of the Framework US store, without signing in, by its line id (from list_cart_items or add_to_cart). The whole line goes, whatever its quantity. Returns the line removed and the bag after the removal: its remaining lines, item count, subtotal and total. Fails with a UserError when the bag has no line with that id, naming the ids it has. The bag lives in the browser's cookies: run it in the same browser as add_to_cart. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

- Site: frame.work
- Address: `reduck/frame.work/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/frame.work/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/frame.work/remove_from_cart
```

## Input

- `line_id` (string, required): The bag line to remove, as list_cart_items or add_to_cart return it (line_id).

## Output

- `items` (array, required)
- `total` (number | null, required)
- `removed` (object, required)
- `currency` (string, required)
- `subtotal` (number | null, required): Null when the bag is now empty (it shows no summary).
- `item_count` (integer, required)

## FAQ

### What does "Remove item from Framework US bag" do?

Remove one line from the bag of the Framework US store, without signing in, by its line id (from list_cart_items or add_to_cart). The whole line goes, whatever its quantity. Returns the line removed and the bag after the removal: its remaining lines, item count, subtotal and total. Fails with a UserError when the bag has no line with that id, naming the ids it has. The bag lives in the browser's cookies: run it in the same browser as add_to_cart. Callers must run it on a managed browser with a proxy in the United States (browser "cloud", country "US"): from other countries frame.work serves another store.

### How do I automatically remove item from Framework US bag on frame.work?

Ask an AI agent connected to Reduck to run reduck/frame.work/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/remove_from_cart

### Is there a frame.work API to remove item from Framework US bag?

You do not need one. "Remove item from Framework US bag" drives the real frame.work pages in a browser, so it works whether or not frame.work offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns items, total, removed, currency, subtotal, item_count.

### Do I need to be logged in to frame.work?

No. It only uses pages of frame.work that are reachable without signing in.

### Does it change anything on frame.work, or only read data?

It makes changes on frame.work, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/frame.work/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/frame.work/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/frame.work/remove_from_cart
