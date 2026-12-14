# List refurbed.de cart items

Automatically list refurbed.de cart items on refurbed.de. List the items in the guest cart of refurbed.de, the German shop of refurbished tech, in this browser. Returns each line of the cart page (offer, product and variant ids, name, variant name, appearance grade, battery, URL, image, unit price in euros as a number and as written, quantity, delivery line), the number of units in the cart, the order total and the service fee. An empty cart returns no items and a count of 0. The cart is the one of the browser (as add_to_cart fills it), not of an account. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): The number of units the cart holds, all lines together.
- `empty` (boolean, required): True when the cart page says the cart is empty.
- `items` (array, required): The lines of the cart, in the order of the cart page.
- `total` (number | null, optional): In EUR, with the service fee. Null on an empty cart.
- `total_text` (string | null, optional)
- `service_fee` (number | null, optional): In EUR.
- `service_fee_text` (string | null, optional)

## FAQ

### What does "List refurbed.de cart items" do?

List the items in the guest cart of refurbed.de, the German shop of refurbished tech, in this browser. Returns each line of the cart page (offer, product and variant ids, name, variant name, appearance grade, battery, URL, image, unit price in euros as a number and as written, quantity, delivery line), the number of units in the cart, the order total and the service fee. An empty cart returns no items and a count of 0. The cart is the one of the browser (as add_to_cart fills it), not of an account. Texts are in German.

### How do I automatically list refurbed.de cart items on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_cart_items

### Is there a refurbed.de API to list refurbed.de cart items?

You do not need one. "List refurbed.de cart items" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, empty, items, total, total_text, service_fee, service_fee_text.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It only reads. It looks things up on refurbed.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/list_cart_items
