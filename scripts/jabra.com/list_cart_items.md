# List Jabra US cart items

Automatically list Jabra US cart items on jabra.com. List the items in the browser's guest cart at Jabra's US store (www.jabra.com), as Add Jabra US product to cart fills it. No sign-in is needed. Each line has its SKU, name, quantity, unit price, the line total before and after its discounts, and the discounts; the cart has its item count, subtotal and total in US dollars. An empty cart (a browser that never added anything) returns an empty list. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as the adds.

- Site: jabra.com
- Address: `reduck/jabra.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer, optional)

## FAQ

### What does "List Jabra US cart items" do?

List the items in the browser's guest cart at Jabra's US store (www.jabra.com), as Add Jabra US product to cart fills it. No sign-in is needed. Each line has its SKU, name, quantity, unit price, the line total before and after its discounts, and the discounts; the cart has its item count, subtotal and total in US dollars. An empty cart (a browser that never added anything) returns an empty list. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as the adds.

### How do I automatically list Jabra US cart items on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_cart_items

### Is there a jabra.com API to list Jabra US cart items?

You do not need one. "List Jabra US cart items" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, subtotal, cart_count.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It only reads. It looks things up on jabra.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/list_cart_items
