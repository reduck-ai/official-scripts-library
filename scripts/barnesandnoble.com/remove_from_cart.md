# Remove a product from the Barnes & Noble cart

Automatically remove a product from the Barnes & Noble cart on barnesandnoble.com. Remove one product from the Barnes & Noble (barnesandnoble.com, US) cart of the browser, by its EAN or its cart line id (from list_cart_items): the whole line leaves the cart. No sign-in is needed. Returns the line removed and its quantity. A product that is not in the cart is refused. Run cart scripts one at a time on one browser.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/remove_from_cart
```

## Input

- `ean` (string, optional): The EAN of the product to remove, as list_cart_items returns it. Give ean or line_id.
- `line_id` (string, optional): The id of the cart line to remove, as list_cart_items returns it. Give ean or line_id.

## Output

- `ean` (string, required)
- `line_id` (string, required)
- `quantity_removed` (number, required): The whole quantity of the line: the line leaves the cart.
- `title` (string | null, optional)

## FAQ

### What does "Remove a product from the Barnes & Noble cart" do?

Remove one product from the Barnes & Noble (barnesandnoble.com, US) cart of the browser, by its EAN or its cart line id (from list_cart_items): the whole line leaves the cart. No sign-in is needed. Returns the line removed and its quantity. A product that is not in the cart is refused. Run cart scripts one at a time on one browser.

### How do I automatically remove a product from the Barnes & Noble cart on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/remove_from_cart

### Is there a barnesandnoble.com API to remove a product from the Barnes & Noble cart?

You do not need one. "Remove a product from the Barnes & Noble cart" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: ean, line_id.

### What does it return?

It returns ean, title, line_id, quantity_removed.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It makes changes on barnesandnoble.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/remove_from_cart
