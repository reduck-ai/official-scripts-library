# List the items in the AT&T cart

Automatically list the items in the AT&T cart on att.com. List the items in the AT&T online store cart of this browser (no sign-in needed), as the cart page shows them: for each, its SKU and product id, name, quantity, price and price before discount in USD, unit price, picture and product page URL. Also returns the cart totals: due today with and without tax, the tax, the savings, and due monthly. An empty cart returns an empty list.

- Site: att.com
- Address: `reduck/att.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/list_cart_items
```

## Input

It takes no input.

## Output

- `empty` (boolean, required): True when the cart holds nothing.
- `items` (array, required): The items of the cart, in the cart's order.
- `currency` (string, required): Currency of every amount: USD.
- `tax` (number | null, optional): Estimated tax due today.
- `due_today` (number | null, optional): Amount due today, tax included, as the cart's summary shows it.
- `item_count` (integer | null, optional): Number of units in the cart, as the cart counts them.
- `due_monthly` (number | null, optional): Amount due monthly (phones on installments, plans).
- `savings_today` (number | null, optional): What the cart says you save today.
- `due_today_before_tax` (number | null, optional): Amount due today before tax.

## FAQ

### What does "List the items in the AT&T cart" do?

List the items in the AT&T online store cart of this browser (no sign-in needed), as the cart page shows them: for each, its SKU and product id, name, quantity, price and price before discount in USD, unit price, picture and product page URL. Also returns the cart totals: due today with and without tax, the tax, the savings, and due monthly. An empty cart returns an empty list.

### How do I automatically list the items in the AT&T cart on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/list_cart_items

### Is there a att.com API to list the items in the AT&T cart?

You do not need one. "List the items in the AT&T cart" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tax, empty, items, currency, due_today, item_count, due_monthly, savings_today, due_today_before_tax.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It only reads. It looks things up on att.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/list_cart_items
