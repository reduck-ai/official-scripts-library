# Remove an item from the BenQ US cart

Automatically remove an item from the BenQ US cart on benq.com. Remove one line from the browser's BenQ US store cart (buy.benq.com/us-buy, the guest cart add_to_cart fills), as the cart page's Remove item control does, whatever its quantity. Takes the line's item_id from list_cart_items or add_to_cart, or the product's SKU. Returns the line removed and the cart after it. A line the cart does not have is refused with the lines it has, and nothing changes.

- Site: benq.com
- Address: `reduck/benq.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/remove_from_cart
```

## Input

- `sku` (string, optional): The product to remove, by its SKU (for example TH671ST-001), when item_id is not given.
- `item_id` (string, optional): The cart line to remove, by its item_id from list_cart_items or add_to_cart.

## Output

- `items` (array, required)
- `removed` (object, required)
- `total` (number | null, optional)
- `cart_url` (string, optional)
- `total_text` (string | null, optional)

## FAQ

### What does "Remove an item from the BenQ US cart" do?

Remove one line from the browser's BenQ US store cart (buy.benq.com/us-buy, the guest cart add_to_cart fills), as the cart page's Remove item control does, whatever its quantity. Takes the line's item_id from list_cart_items or add_to_cart, or the product's SKU. Returns the line removed and the cart after it. A line the cart does not have is refused with the lines it has, and nothing changes.

### How do I automatically remove an item from the BenQ US cart on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/remove_from_cart

### Is there a benq.com API to remove an item from the BenQ US cart?

You do not need one. "Remove an item from the BenQ US cart" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns items, total, removed, cart_url, total_text.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It makes changes on benq.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/remove_from_cart
