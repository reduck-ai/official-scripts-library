# List the items in the Thomann cart

Automatically list the items in the Thomann cart on thomann.de. List the items in your Thomann basket, with brand, availability and prices in euros.

- Site: thomann.de
- Address: `reduck/thomann.de/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the basket before you buy, or before you remove a product. You get each line with its article number, name, quantity, prices, availability and link, plus the number of units and the total. Each line also has the value that the Remove a product from the Thomann cart script asks for. Nothing is paid or ordered, and no account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thomann.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thomann.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `subtotal` (number, required)
- `currency` (string, optional)

## FAQ

### What does "List the items in the Thomann cart" do?

List the Thomann (thomann.de, Germany) basket of this browser, as a guest: for each line its line id, article number, name, brand, quantity, unit price, line price and struck-through price in euros, availability, link, image and the review_hash that Remove a product from the Thomann cart asks for, plus the number of units and the total of the items. An empty basket gives count 0 and no lines. Nothing is paid or ordered.

### How do I automatically list the items in the Thomann cart on thomann.de?

Ask an AI agent connected to Reduck to run reduck/thomann.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/list_cart_items

### Is there a thomann.de API to list the items in the Thomann cart?

You do not need one. "List the items in the Thomann cart" drives the real thomann.de pages in a browser, so it works whether or not thomann.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to thomann.de?

No. It only uses pages of thomann.de that are reachable without signing in.

### Does it change anything on thomann.de, or only read data?

It only reads. It looks things up on thomann.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thomann.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thomann.de/list_cart_items
