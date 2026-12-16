# List Sonos US cart items

Automatically list Sonos US cart items on sonos.com. List the items in the cart of Sonos's US store (sonos.com/en-us/cart), which needs no sign-in: the cart of the browser the script runs on. Each line comes with its line id (what remove_from_cart takes), product id and URL, name, color, quantity, price after discounts and before them in USD with the text the page writes, the discount it shows, the delivery notice of the line (such as a backorder date) and its picture. Also returns the number of units and the cart total. An empty cart returns items empty.

- Site: sonos.com
- Address: `reduck/sonos.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required): Cart page read.
- `items` (array, required): Cart lines in page order. Empty when the cart is empty.
- `total` (number | null, required): Cart total in USD as the order summary shows it, null when the cart is empty.
- `currency` (string | null, required)
- `cart_count` (integer, required): Units the cart heading counts, 0 when empty.
- `total_text` (string | null, optional)

## FAQ

### What does "List Sonos US cart items" do?

List the items in the cart of Sonos's US store (sonos.com/en-us/cart), which needs no sign-in: the cart of the browser the script runs on. Each line comes with its line id (what remove_from_cart takes), product id and URL, name, color, quantity, price after discounts and before them in USD with the text the page writes, the discount it shows, the delivery notice of the line (such as a backorder date) and its picture. Also returns the number of units and the cart total. An empty cart returns items empty.

### How do I automatically list Sonos US cart items on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_cart_items

### Is there a sonos.com API to list Sonos US cart items?

You do not need one. "List Sonos US cart items" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, items, total, currency, cart_count, total_text.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It only reads. It looks things up on sonos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/list_cart_items
