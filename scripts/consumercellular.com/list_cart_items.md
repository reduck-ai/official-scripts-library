# List the Consumer Cellular cart

Automatically list the Consumer Cellular cart on consumercellular.com. List what is in the Consumer Cellular (consumercellular.com) cart of the browser, signed in or not, as its cart page shows it: each device line (item id, product, variant, payment plan, quantity, due today and monthly, with fees such as the network activation fee), the accessories and cellular plans of the cart, the total due today and the monthly charges. An empty cart returns empty lists. Pass an item id to remove_from_cart to remove a line.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_cart_items
```

## Input

It takes no input.

## Output

- `url` (string, required)
- `count` (integer, required)
- `plans` (array, required): The cellular plans of the cart, as the site gives them.
- `devices` (array, required)
- `accessories` (array, required): The accessories of the cart, as the site gives them.
- `currency` (string, optional)
- `due_today` (number | null, optional): Total due today, in USD, before taxes.
- `due_monthly` (number | null, optional): The monthly total the cart page shows, in USD.
- `monthly_charges` (array, optional)
- `due_today_before_discount` (number | null, optional)

## FAQ

### What does "List the Consumer Cellular cart" do?

List what is in the Consumer Cellular (consumercellular.com) cart of the browser, signed in or not, as its cart page shows it: each device line (item id, product, variant, payment plan, quantity, due today and monthly, with fees such as the network activation fee), the accessories and cellular plans of the cart, the total due today and the monthly charges. An empty cart returns empty lists. Pass an item id to remove_from_cart to remove a line.

### How do I automatically list the Consumer Cellular cart on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_cart_items

### Is there a consumercellular.com API to list the Consumer Cellular cart?

You do not need one. "List the Consumer Cellular cart" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, count, plans, devices, currency, due_today, accessories, due_monthly, monthly_charges, due_today_before_discount.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It only reads. It looks things up on consumercellular.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/list_cart_items
