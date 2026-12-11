# List Mango bag items

Automatically list Mango bag items on mango.com. List the items in the guest shopping bag of this browser in a Mango shop (country and language, us/en by default), as the shop holds it: the number of units, the subtotal, the delivery cost and the total with their currency, and each line with its item id, product id, color id, size id, quantity, unit price now and before a discount, seller and stock state. No sign-in is needed. An empty bag returns no lines and a count of 0.

- Site: mango.com
- Address: `reduck/mango.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/list_cart_items
```

## Input

- `country` (string, optional): Country code of the Mango shop, for example us, gb, fr. Each shop has its own bag.
- `language` (string, optional): Language of the shop, for example en, fr, es.

## Output

- `items` (array, required): Lines of the bag, newest first as the shop orders them.
- `total_items` (integer | null, required): Units in the bag.
- `total` (number | null, optional): Total with delivery, as the bag shows it.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): Items total.
- `delivery_cost` (number | null, optional)

## FAQ

### What does "List Mango bag items" do?

List the items in the guest shopping bag of this browser in a Mango shop (country and language, us/en by default), as the shop holds it: the number of units, the subtotal, the delivery cost and the total with their currency, and each line with its item id, product id, color id, size id, quantity, unit price now and before a discount, seller and stock state. No sign-in is needed. An empty bag returns no lines and a count of 0.

### How do I automatically list Mango bag items on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/list_cart_items

### Is there a mango.com API to list Mango bag items?

You do not need one. "List Mango bag items" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Optional: country, language.

### What does it return?

It returns items, total, currency, subtotal, total_items, delivery_cost.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It only reads. It looks things up on mango.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/list_cart_items
