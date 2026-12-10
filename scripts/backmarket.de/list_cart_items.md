# List Back Market Germany cart items

Automatically list Back Market Germany cart items on backmarket.de. Lists the items in the Back Market Germany (backmarket.de) cart of this browser, as the site holds it: each line with its offer id, product id, name, link, seller, condition, quantity and its maximum, unit and line price in EUR and the price when new, plus the item count, the items total, the service fee and the total. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

- Site: backmarket.de
- Address: `reduck/backmarket.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (number, required): Units in the cart.
- `lines` (array, required): Every line of the cart.
- `total` (number | null, optional): What the order costs, with the service fee and the delivery, in EUR.
- `currency` (string | null, optional)
- `itemsTotal` (number | null, optional): The price of the items, in EUR.
- `serviceFee` (number | null, optional): The service fee of the order, in EUR.

## FAQ

### What does "List Back Market Germany cart items" do?

Lists the items in the Back Market Germany (backmarket.de) cart of this browser, as the site holds it: each line with its offer id, product id, name, link, seller, condition, quantity and its maximum, unit and line price in EUR and the price when new, plus the item count, the items total, the service fee and the total. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Back Market Germany cart items on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_cart_items

### Is there a backmarket.de API to list Back Market Germany cart items?

You do not need one. "List Back Market Germany cart items" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency, itemsTotal, serviceFee.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It only reads. It looks things up on backmarket.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/list_cart_items
