# List the Galaxus France cart

Automatically list the Galaxus France cart on galaxus.fr. List the lines of the cart of a browser that is not signed in on Galaxus France (galaxus.fr): for each line the product number, name, version (properties), brand, category, link, picture, quantity, unit price, line total and line total before a discount in euros, maximum order quantity, kind of offer (Galaxus or a marketplace seller), stock class and delivery window, plus the number of items, the cart total, the delivery surcharge and the rebate. An empty cart returns items empty. No sign-in is necessary.

- Site: galaxus.fr
- Address: `reduck/galaxus.fr/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galaxus.fr/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_cart_items
```

## Input

It takes no input.

## Output

- `empty` (boolean, required): True when the cart holds nothing.
- `items` (array, required): The cart lines, in the cart's order.
- `total` (number | null, required): Total of the cart with VAT.
- `currency` (string | null, required): Currency code of the prices (EUR).
- `item_count` (integer, required): Number of items in the cart, all products together.
- `rebate` (number | null, optional): The rebate on the cart total (0 when there is none).
- `delivery_surcharge` (number | null, optional): The delivery surcharge the cart adds (0 when there is none).

## FAQ

### What does "List the Galaxus France cart" do?

List the lines of the cart of a browser that is not signed in on Galaxus France (galaxus.fr): for each line the product number, name, version (properties), brand, category, link, picture, quantity, unit price, line total and line total before a discount in euros, maximum order quantity, kind of offer (Galaxus or a marketplace seller), stock class and delivery window, plus the number of items, the cart total, the delivery surcharge and the rebate. An empty cart returns items empty. No sign-in is necessary.

### How do I automatically list the Galaxus France cart on galaxus.fr?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_cart_items

### Is there a galaxus.fr API to list the Galaxus France cart?

You do not need one. "List the Galaxus France cart" drives the real galaxus.fr pages in a browser, so it works whether or not galaxus.fr offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns empty, items, total, rebate, currency, item_count, delivery_surcharge.

### Do I need to be logged in to galaxus.fr?

No. It only uses pages of galaxus.fr that are reachable without signing in.

### Does it change anything on galaxus.fr, or only read data?

It only reads. It looks things up on galaxus.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galaxus.fr/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galaxus.fr/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galaxus.fr/list_cart_items
