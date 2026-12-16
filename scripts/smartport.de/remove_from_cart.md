# Remove an offer from the smartport.de cart

Automatically remove an offer from the smartport.de cart on smartport.de. Removes the line of one offer from the cart of the browser in the German smartport store (smartport.de opens it at smartport.com/en-de), with no sign-in needed, as the cart page's remove button does: the whole line goes, whatever its quantity. Pass the offer id (variant_id of add_to_cart or list_cart_items). Returns the line that was removed and the cart after it (its lines, number of items, subtotal and total in EUR). An offer that is not in the cart, or an empty cart, is refused with a message that says so.

- Site: smartport.de
- Address: `reduck/smartport.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/remove_from_cart
```

## Input

- `variant_id` (string, required): The offer whose line to remove: the variant_id of add_to_cart or list_cart_items (the ?variant= of the offer's link).

## Output

- `items` (array, required): The cart lines after the removal, with the fields of list_cart_items.
- `total` (number | null, required)
- `removed` (object, required): The cart line as it was before the removal.
- `currency` (string | null, required): EUR.
- `subtotal` (number | null, required)
- `item_count` (integer, required): Number of items left, all lines together.

## FAQ

### What does "Remove an offer from the smartport.de cart" do?

Removes the line of one offer from the cart of the browser in the German smartport store (smartport.de opens it at smartport.com/en-de), with no sign-in needed, as the cart page's remove button does: the whole line goes, whatever its quantity. Pass the offer id (variant_id of add_to_cart or list_cart_items). Returns the line that was removed and the cart after it (its lines, number of items, subtotal and total in EUR). An offer that is not in the cart, or an empty cart, is refused with a message that says so.

### How do I automatically remove an offer from the smartport.de cart on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/remove_from_cart

### Is there a smartport.de API to remove an offer from the smartport.de cart?

You do not need one. "Remove an offer from the smartport.de cart" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Required: variant_id.

### What does it return?

It returns items, total, removed, currency, subtotal, item_count.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It makes changes on smartport.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/remove_from_cart
