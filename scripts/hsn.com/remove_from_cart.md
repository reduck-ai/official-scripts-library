# Remove from HSN bag

Automatically remove from HSN bag on hsn.com. Remove one line from this browser's HSN guest bag, by its line id (the bag_item_id Add to HSN bag returns, or a line_id of List HSN bag items), with the bag's own Remove button. Returns the line removed (product id and title) and the number of items left in the bag. A line id that is not in the bag fails with an error that lists the bag's line ids, and nothing is removed. The bag belongs to the browser: run it in the same managed US browser session (browser "cloud", country "US") as Add to HSN bag.

- Site: hsn.com
- Address: `reduck/hsn.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/remove_from_cart
```

## Input

- `line_id` (string, required): HSN's id of the bag line to remove: bag_item_id from hsn.com/add_to_cart, or line_id from hsn.com/list_cart_items.

## Output

- `line_id` (string, required)
- `removed` (boolean, required): True when the line is gone from the bag after HSN answered.
- `item_count` (integer, required): The count the bag's heading gives after the removal.
- `title` (string | null, optional): The title of the line removed.
- `bag_url` (string, optional)
- `product_id` (string | null, optional): The product of the line removed.

## FAQ

### What does "Remove from HSN bag" do?

Remove one line from this browser's HSN guest bag, by its line id (the bag_item_id Add to HSN bag returns, or a line_id of List HSN bag items), with the bag's own Remove button. Returns the line removed (product id and title) and the number of items left in the bag. A line id that is not in the bag fails with an error that lists the bag's line ids, and nothing is removed. The bag belongs to the browser: run it in the same managed US browser session (browser "cloud", country "US") as Add to HSN bag.

### How do I automatically remove from HSN bag on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/remove_from_cart

### Is there a hsn.com API to remove from HSN bag?

You do not need one. "Remove from HSN bag" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Required: line_id.

### What does it return?

It returns title, bag_url, line_id, removed, item_count, product_id.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It makes changes on hsn.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/remove_from_cart
