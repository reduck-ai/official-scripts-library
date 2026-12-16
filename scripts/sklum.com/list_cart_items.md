# List Sklum cart items

Automatically list Sklum cart items on sklum.com. List the items in the Sklum France cart of this browser, with prices and the subtotal.

- Site: sklum.com
- Address: `reduck/sklum.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before checkout. You get the number of units, the subtotal in euros before shipping, and each line with its name, variant, quantity, unit price and line price. Each line also has the values to pass to the script that removes it from the cart. It is the guest cart of the browser, so no account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sklum.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sklum.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `items` (array, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "List Sklum cart items" do?

List the items in the Sklum France (sklum.com/fr) cart of this browser, as the site holds it: the number of units, the subtotal in euros (before shipping), and each line with its item_id and review_hash to pass to Remove a product from the Sklum cart, product id, variant (offer_id), name, seller (always Sklum), quantity, unit price and line price. The cart is the guest cart of the browser, so no sign-in is needed. An empty cart returns an empty list and a zero count.

### How do I automatically list Sklum cart items on sklum.com?

Ask an AI agent connected to Reduck to run reduck/sklum.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/list_cart_items

### Is there a sklum.com API to list Sklum cart items?

You do not need one. "List Sklum cart items" drives the real sklum.com pages in a browser, so it works whether or not sklum.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal.

### Do I need to be logged in to sklum.com?

No. It only uses pages of sklum.com that are reachable without signing in.

### Does it change anything on sklum.com, or only read data?

It only reads. It looks things up on sklum.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sklum.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sklum.com/list_cart_items
