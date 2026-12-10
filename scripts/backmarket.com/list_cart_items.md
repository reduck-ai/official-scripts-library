# List the Back Market US cart

Automatically list the Back Market US cart on backmarket.com. Lists the items in the cart of the browser on Back Market US (backmarket.com/en-us), as the cart page shows them: for each line its offer id (for remove_from_cart), product id, title, condition, quantity, unit price, price new, seller, availability and delivery window, then the units, subtotal, shipping, Quality Assurance Fee, estimated taxes and total. An empty cart returns items empty. Opening the cart page can let Back Market replace an item that is no longer sold with the same product from another seller, as it does for a person.

- Site: backmarket.com
- Address: `reduck/backmarket.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the cart, in the order of the cart page.
- `total_quantity` (integer, required)
- `total` (number | null, optional)
- `currency` (string | null, optional): ISO code, USD.
- `shipping` (number | null, optional)
- `subtotal` (number | null, optional)
- `estimated_taxes` (number | null, optional)
- `quality_assurance_fee` (number | null, optional)

## FAQ

### What does "List the Back Market US cart" do?

Lists the items in the cart of the browser on Back Market US (backmarket.com/en-us), as the cart page shows them: for each line its offer id (for remove_from_cart), product id, title, condition, quantity, unit price, price new, seller, availability and delivery window, then the units, subtotal, shipping, Quality Assurance Fee, estimated taxes and total. An empty cart returns items empty. Opening the cart page can let Back Market replace an item that is no longer sold with the same product from another seller, as it does for a person.

### How do I automatically list the Back Market US cart on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_cart_items

### Is there a backmarket.com API to list the Back Market US cart?

You do not need one. "List the Back Market US cart" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, shipping, subtotal, total_quantity, estimated_taxes, quality_assurance_fee.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/list_cart_items
