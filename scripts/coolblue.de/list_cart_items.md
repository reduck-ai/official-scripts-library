# List Coolblue Germany cart items

Automatically list Coolblue Germany cart items on coolblue.de. See what is in the Coolblue Germany cart of this browser, with prices in euros and the cart total.

- Site: coolblue.de
- Address: `reduck/coolblue.de/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

For each line you get the product number, name, quantity, unit price and line price, and a check code for the Remove from Coolblue Germany cart script. The site does not give the seller or the offer id. An empty cart returns an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)

## FAQ

### What does "List Coolblue Germany cart items" do?

List the items in the Coolblue Germany (coolblue.de) shopping cart of this browser, as the site holds it: for each line its line id, product number, name, quantity, unit price, line price in euros and a review_hash (pass it to Remove from Coolblue Germany cart), plus the number of items and the cart total. The cart is the browser's guest cart, so no sign-in is needed. An empty cart returns an empty list and a zero count. Offer id and seller are not given by the site and are null.

### How do I automatically list Coolblue Germany cart items on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_cart_items

### Is there a coolblue.de API to list Coolblue Germany cart items?

You do not need one. "List Coolblue Germany cart items" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It only reads. It looks things up on coolblue.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/list_cart_items
