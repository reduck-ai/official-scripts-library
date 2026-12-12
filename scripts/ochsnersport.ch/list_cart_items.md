# List the items in the Ochsner Sport cart

Automatically list the items in the Ochsner Sport cart on ochsnersport.ch. List the items in your Ochsner Sport cart, with size, colour, availability and prices in Swiss francs.

- Site: ochsnersport.ch
- Address: `reduck/ochsnersport.ch/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the cart before you buy, or before you remove a product. You get each line with its product, size, colour, quantity, prices, availability and link, plus the number of units and the total. Each line also has the value that the Remove a product from the Ochsner Sport cart script asks for. Nothing is paid or ordered, and no account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ochsnersport.ch/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `subtotal` (number, required)
- `currency` (string, optional)

## FAQ

### What does "List the items in the Ochsner Sport cart" do?

List the Ochsner Sport (ochsnersport.ch, Switzerland) cart of this browser, as a guest: for each line its line id, product id, offer id (the size), name, size, colour, article number, quantity, whether it is still available, unit price, line price and struck-through price in Swiss francs, link and the review_hash that Remove a product from the Ochsner Sport cart asks for, plus the number of units and the total. An empty cart gives count 0 and no lines. Nothing is paid or ordered.

### How do I automatically list the items in the Ochsner Sport cart on ochsnersport.ch?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/list_cart_items

### Is there a ochsnersport.ch API to list the items in the Ochsner Sport cart?

You do not need one. "List the items in the Ochsner Sport cart" drives the real ochsnersport.ch pages in a browser, so it works whether or not ochsnersport.ch offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, currency, subtotal.

### Do I need to be logged in to ochsnersport.ch?

No. It only uses pages of ochsnersport.ch that are reachable without signing in.

### Does it change anything on ochsnersport.ch, or only read data?

It only reads. It looks things up on ochsnersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ochsnersport.ch/list_cart_items
