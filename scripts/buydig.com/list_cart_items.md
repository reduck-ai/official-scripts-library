# List BuyDig cart items

Automatically list BuyDig cart items on buydig.com. List the items in the BuyDig.com cart of this browser (no sign-in needed): each product's SKU, title, URL, picture, unit price, quantity and stock note, with the protection plan in the cart for it (code, name, price, quantity), plus the item count, subtotal and order total the cart page shows. An empty cart returns an empty list.

- Site: buydig.com
- Address: `reduck/buydig.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `item_count` (integer | null, optional): The count in the cart's header.
- `subtotal_text` (string | null, optional)
- `order_total_text` (string | null, optional)

## FAQ

### What does "List BuyDig cart items" do?

List the items in the BuyDig.com cart of this browser (no sign-in needed): each product's SKU, title, URL, picture, unit price, quantity and stock note, with the protection plan in the cart for it (code, name, price, quantity), plus the item count, subtotal and order total the cart page shows. An empty cart returns an empty list.

### How do I automatically list BuyDig cart items on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_cart_items

### Is there a buydig.com API to list BuyDig cart items?

You do not need one. "List BuyDig cart items" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, subtotal, item_count, subtotal_text, order_total_text.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It only reads. It looks things up on buydig.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/list_cart_items
