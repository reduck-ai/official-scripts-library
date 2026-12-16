# List the Sony Store Germany cart

Automatically list the Sony Store Germany cart on sony.de. Lists the lines of the guest cart of the browser on the Sony Store Germany (www.sony.de/store/cart), as its cart page reads them: for each line its entry number, product code, name, link, picture, quantity, the most the store sells per order, unit price, price before a discount, line price and savings, stock and delivery; and the cart's line count, item count, subtotal, savings, total, tax, delivery cost and order promotions. A browser with no cart returns no lines. Run it in the browser that holds the cart, like add_to_cart (a managed browser in Germany).

- Site: sony.de
- Address: `reduck/sony.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the cart, in its order. Empty when the browser has no cart.
- `total` (number | null, required): The total of the cart, with delivery and tax.
- `cart_url` (string, required)
- `currency` (string | null, required): ISO 4217 code (EUR).
- `subtotal` (number | null, required): The total of the items, before delivery.
- `item_count` (integer, required): How many items the cart holds, all lines together.
- `line_count` (integer, required): How many lines (products) the cart holds.
- `tax` (number | null, optional)
- `savings` (number | null, optional): What the discounts of the cart save. Null when none.
- `promotions` (array, optional): The order promotions the store applies or offers for this cart.
- `delivery_cost` (number | null, optional): Null until the store sets a delivery mode.

## FAQ

### What does "List the Sony Store Germany cart" do?

Lists the lines of the guest cart of the browser on the Sony Store Germany (www.sony.de/store/cart), as its cart page reads them: for each line its entry number, product code, name, link, picture, quantity, the most the store sells per order, unit price, price before a discount, line price and savings, stock and delivery; and the cart's line count, item count, subtotal, savings, total, tax, delivery cost and order promotions. A browser with no cart returns no lines. Run it in the browser that holds the cart, like add_to_cart (a managed browser in Germany).

### How do I automatically list the Sony Store Germany cart on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/list_cart_items

### Is there a sony.de API to list the Sony Store Germany cart?

You do not need one. "List the Sony Store Germany cart" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tax, items, total, savings, cart_url, currency, subtotal, item_count, line_count, promotions, delivery_cost.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It only reads. It looks things up on sony.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/list_cart_items
