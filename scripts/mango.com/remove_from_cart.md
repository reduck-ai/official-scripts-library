# Remove Mango bag item

Automatically remove Mango bag item on mango.com. Remove one line from the guest shopping bag of this browser in a Mango shop (country and language, us/en by default), whatever its quantity, by its item id from List Mango bag items, and return the bag afterwards: the unit count, subtotal, delivery cost, total, currency and the lines left, plus removed. A line that is not in the bag gives removed false and the bag unchanged, not an error. No sign-in is needed.

- Site: mango.com
- Address: `reduck/mango.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/remove_from_cart
```

## Input

- `item_id` (string, required): Item id of the bag line, from List Mango bag items (items[].item_id), for example 3703599399OR00.
- `country` (string, optional): Country code of the Mango shop whose bag holds the line.
- `language` (string, optional): Language of the shop.

## Output

- `items` (array, required): Lines left in the bag.
- `item_id` (string, required)
- `removed` (boolean, required): True when the line was in the bag and the shop removed it.
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `total_items` (integer | null, optional): Units left in the bag.
- `delivery_cost` (number | null, optional)

## FAQ

### What does "Remove Mango bag item" do?

Remove one line from the guest shopping bag of this browser in a Mango shop (country and language, us/en by default), whatever its quantity, by its item id from List Mango bag items, and return the bag afterwards: the unit count, subtotal, delivery cost, total, currency and the lines left, plus removed. A line that is not in the bag gives removed false and the bag unchanged, not an error. No sign-in is needed.

### How do I automatically remove Mango bag item on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/remove_from_cart

### Is there a mango.com API to remove Mango bag item?

You do not need one. "Remove Mango bag item" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Required: item_id. Optional: country, language.

### What does it return?

It returns items, total, item_id, removed, currency, subtotal, total_items, delivery_cost.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It makes changes on mango.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/remove_from_cart
