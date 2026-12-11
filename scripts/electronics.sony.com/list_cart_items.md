# List the Sony Electronics US cart

Automatically list the Sony Electronics US cart on electronics.sony.com. List the items in the cart of the browser on Sony Electronics' US store (electronics.sony.com), without signing in. Each line has its line number, product code, name, model, URL and picture, the option shown (for example "Color : Black"), quantity and the most the store allows, unit price, price before a discount, line total, stock status and delivery estimate. Also returns the cart's number, item count, subtotal, savings and total as the store shows them. An empty cart returns no line.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `currency` (string, required): USD.
- `total_items` (integer, required): The sum of the quantities.
- `code` (string | null, optional): Null when the browser has no cart.
- `total` (number | null, optional)
- `subtotal` (number | null, optional)
- `total_text` (string | null, optional)
- `subtotal_text` (string | null, optional)
- `total_savings_text` (string | null, optional)

## FAQ

### What does "List the Sony Electronics US cart" do?

List the items in the cart of the browser on Sony Electronics' US store (electronics.sony.com), without signing in. Each line has its line number, product code, name, model, URL and picture, the option shown (for example "Color : Black"), quantity and the most the store allows, unit price, price before a discount, line total, stock status and delivery estimate. Also returns the cart's number, item count, subtotal, savings and total as the store shows them. An empty cart returns no line.

### How do I automatically list the Sony Electronics US cart on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_cart_items

### Is there a electronics.sony.com API to list the Sony Electronics US cart?

You do not need one. "List the Sony Electronics US cart" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns code, items, total, currency, subtotal, total_text, total_items, subtotal_text, total_savings_text.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It only reads. It looks things up on electronics.sony.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/list_cart_items
