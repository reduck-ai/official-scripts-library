# Remove a line from the Back Market Germany cart

Automatically remove a line from the Back Market Germany cart on backmarket.de. Removes one line from the cart of the browser on Back Market Germany (backmarket.de), by its offer id or its product id as list_cart_items returns them, with the delete button of the cart page. The whole line goes, whatever its quantity. Returns whether a line was removed, the removed line (offer id, product id, name, seller, condition, quantity, prices in EUR) and the cart that stays, with the item count, the items total, the service fee and the total. When the cart has no such line, nothing changes and removed is false. Works as a guest, with no account: the cart lives in the browser.

- Site: backmarket.de
- Address: `reduck/backmarket.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/remove_from_cart
```

## Input

- `offer_id` (string, optional): The offer id of the cart line to remove (offerId of list_cart_items). Give offer_id or product_id; offer_id wins when both are given.
- `product_id` (string, optional): The product id of the cart line to remove (productId of list_cart_items). The first line of this product goes.

## Output

- `line` (object | null, required): The line as it was before the removal. Null when the cart had no such line.
- `count` (number, required): Units in the cart afterwards.
- `lines` (array, required): The lines that stay in the cart.
- `removed` (boolean, required): True when the cart had the line and it was removed; false when the cart had no such line and nothing changed.
- `total` (number | null, optional): What the order costs afterwards, in EUR.
- `currency` (string | null, optional)
- `itemsTotal` (number | null, optional): The price of the items left, in EUR.
- `serviceFee` (number | null, optional): In EUR.

## FAQ

### What does "Remove a line from the Back Market Germany cart" do?

Removes one line from the cart of the browser on Back Market Germany (backmarket.de), by its offer id or its product id as list_cart_items returns them, with the delete button of the cart page. The whole line goes, whatever its quantity. Returns whether a line was removed, the removed line (offer id, product id, name, seller, condition, quantity, prices in EUR) and the cart that stays, with the item count, the items total, the service fee and the total. When the cart has no such line, nothing changes and removed is false. Works as a guest, with no account: the cart lives in the browser.

### How do I automatically remove a line from the Back Market Germany cart on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/remove_from_cart

### Is there a backmarket.de API to remove a line from the Back Market Germany cart?

You do not need one. "Remove a line from the Back Market Germany cart" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Optional: offer_id, product_id.

### What does it return?

It returns line, count, lines, total, removed, currency, itemsTotal, serviceFee.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It makes changes on backmarket.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/remove_from_cart
