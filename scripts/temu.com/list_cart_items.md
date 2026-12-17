# List Temu cart items

Automatically list Temu cart items on temu.com. List the items in the Temu US cart of this browser (no sign-in needed): each item's product and variant ids, name, options, quantity, price and price before discount in USD, discount, image, tags, seller id, whether it is selected for checkout, and its state (on sale, sold out, discontinued, needs a new choice of options). Also returns the order summary Temu shows for the selected items. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Temu sends other browsers to its sign-in page. A guest cart lives in the browser, so run it in the same browser as add_to_cart.

- Site: temu.com
- Address: `reduck/temu.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/temu.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/temu.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of items (lines) returned.
- `items` (array, required): The cart's items, in the order Temu lists them, the ones on sale first.
- `currency` (string | null, required): ISO 4217 code of the cart's prices (USD on the US store).
- `savings` (number | null, optional): The discount Temu applies to the selected items, in currency.
- `estimated_total` (number | null, optional): Estimated total of the selected items, before taxes and delivery, in currency.
- `items_total_text` (string | null, optional): Total of the selected items before discounts, as Temu writes it.
- `estimated_total_text` (string | null, optional): The estimated total as Temu writes it.

## FAQ

### What does "List Temu cart items" do?

List the items in the Temu US cart of this browser (no sign-in needed): each item's product and variant ids, name, options, quantity, price and price before discount in USD, discount, image, tags, seller id, whether it is selected for checkout, and its state (on sale, sold out, discontinued, needs a new choice of options). Also returns the order summary Temu shows for the selected items. An empty cart returns an empty list. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Temu sends other browsers to its sign-in page. A guest cart lives in the browser, so run it in the same browser as add_to_cart.

### How do I automatically list Temu cart items on temu.com?

Ask an AI agent connected to Reduck to run reduck/temu.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/temu.com/list_cart_items

### Is there a temu.com API to list Temu cart items?

You do not need one. "List Temu cart items" drives the real temu.com pages in a browser, so it works whether or not temu.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, savings, currency, estimated_total, items_total_text, estimated_total_text.

### Do I need to be logged in to temu.com?

No. It only uses pages of temu.com that are reachable without signing in.

### Does it change anything on temu.com, or only read data?

It only reads. It looks things up on temu.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/temu.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/temu.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/temu.com/list_cart_items
