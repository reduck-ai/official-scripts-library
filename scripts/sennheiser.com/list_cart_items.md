# List Sennheiser US cart items

Automatically list Sennheiser US cart items on sennheiser.com. List the items in the browser's guest cart at Sennheiser's US store (www.sennheiser.com, the pro audio store), as Add Sennheiser US product to cart fills it. No sign-in is needed. Each item has its name, article number, product page URL, picture, quantity, the most the store allows in one line, and the unit price and price before a discount in US dollars. Also returns the item count, the subtotal and the total as the cart shows them, before sales tax. An empty cart returns an empty list.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required)
- `total` (number | null, optional)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `tax_note` (string | null, optional)
- `cart_count` (integer, optional): The sum of the quantities.
- `total_text` (string | null, optional)
- `subtotal_text` (string | null, optional)

## FAQ

### What does "List Sennheiser US cart items" do?

List the items in the browser's guest cart at Sennheiser's US store (www.sennheiser.com, the pro audio store), as Add Sennheiser US product to cart fills it. No sign-in is needed. Each item has its name, article number, product page URL, picture, quantity, the most the store allows in one line, and the unit price and price before a discount in US dollars. Also returns the item count, the subtotal and the total as the cart shows them, before sales tax. An empty cart returns an empty list.

### How do I automatically list Sennheiser US cart items on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_cart_items

### Is there a sennheiser.com API to list Sennheiser US cart items?

You do not need one. "List Sennheiser US cart items" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, total, currency, subtotal, tax_note, cart_count, total_text, subtotal_text.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It only reads. It looks things up on sennheiser.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/list_cart_items
