# List H&M cart items

Automatically list H&M cart items on hm.com. List the items in the guest cart of this browser in an H&M shop (France, United States or Germany, chosen with market; each shop has its own cart), as the shop holds it: the item count, the items total after discounts and before delivery, its currency, and each line with its product id, variant id (offerId, which names the size), name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0.

- Site: hm.com
- Address: `reduck/hm.com/list_cart_items`
- Updated: 2026-11-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hm.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hm.com/list_cart_items
```

## Input

- `market` (string, optional): The H&M shop whose cart to read: fr_fr (France, EUR), en_us (United States, USD) or de_de (Germany, EUR). Each shop has its own cart.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `currency` (string | null, required)

## FAQ

### What does "List H&M cart items" do?

List the items in the guest cart of this browser in an H&M shop (France, United States or Germany, chosen with market; each shop has its own cart), as the shop holds it: the item count, the items total after discounts and before delivery, its currency, and each line with its product id, variant id (offerId, which names the size), name, seller, quantity, unit price and line price. No sign-in is needed. An empty cart returns no lines and a count of 0.

### How do I automatically list H&M cart items on hm.com?

Ask an AI agent connected to Reduck to run reduck/hm.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/list_cart_items

### Is there a hm.com API to list H&M cart items?

You do not need one. "List H&M cart items" drives the real hm.com pages in a browser, so it works whether or not hm.com offers an API for this.

### What information do I need to provide?

Optional: market.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to hm.com?

No. It only uses pages of hm.com that are reachable without signing in.

### Does it change anything on hm.com, or only read data?

It only reads. It looks things up on hm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hm.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hm.com/list_cart_items
