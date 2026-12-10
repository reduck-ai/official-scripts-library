# List PlayStation Direct cart items

Automatically list PlayStation Direct cart items on direct.playstation.com. Lists the items in the PlayStation Direct (direct.playstation.com, US store) guest cart of this browser, as the site holds it: for each line its line id, product code, name, product page link, quantity, maximum order quantity, unit price and line price in USD, plus the number of units and the cart subtotal. No sign-in is needed. An empty cart, or a browser that has no cart yet, returns an empty list and a zero count. Run it on a device, like add_to_cart: the cart of a managed browser stays empty because the site refuses its adds.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Units in the cart, all lines together.
- `lines` (array, required)
- `total` (number | null, optional): The total of the cart's products after reductions, before shipping and tax. Null when the browser has no cart yet.
- `currency` (string | null, optional): ISO 4217 code (USD).

## FAQ

### What does "List PlayStation Direct cart items" do?

Lists the items in the PlayStation Direct (direct.playstation.com, US store) guest cart of this browser, as the site holds it: for each line its line id, product code, name, product page link, quantity, maximum order quantity, unit price and line price in USD, plus the number of units and the cart subtotal. No sign-in is needed. An empty cart, or a browser that has no cart yet, returns an empty list and a zero count. Run it on a device, like add_to_cart: the cart of a managed browser stays empty because the site refuses its adds.

### How do I automatically list PlayStation Direct cart items on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_cart_items

### Is there a direct.playstation.com API to list PlayStation Direct cart items?

You do not need one. "List PlayStation Direct cart items" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total, currency.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/list_cart_items
