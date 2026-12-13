# List the items in the RadioShack cart

Automatically list the items in the RadioShack cart on radioshack.com. List the items in the RadioShack cart of the browser (no sign-in): each line with its cart item id, product id, SKU, title, link, picture, quantity and unit price, plus the number of units in the cart, its subtotal and currency. An empty cart returns no items. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"), in the same browser that added the items: the site blocks browsers outside the US, and a new browser has an empty cart.

- Site: radioshack.com
- Address: `reduck/radioshack.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the cart, in the order of the site.
- `count` (integer | null, optional): The number of units in the cart, as the cart icon counts them.
- `currency` (string | null, optional): Currency code of the prices, such as USD. Null for an empty cart.
- `subtotal` (number | null, optional)

## FAQ

### What does "List the items in the RadioShack cart" do?

List the items in the RadioShack cart of the browser (no sign-in): each line with its cart item id, product id, SKU, title, link, picture, quantity and unit price, plus the number of units in the cart, its subtotal and currency. An empty cart returns no items. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"), in the same browser that added the items: the site blocks browsers outside the US, and a new browser has an empty cart.

### How do I automatically list the items in the RadioShack cart on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_cart_items

### Is there a radioshack.com API to list the items in the RadioShack cart?

You do not need one. "List the items in the RadioShack cart" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, items, currency, subtotal.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It only reads. It looks things up on radioshack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/list_cart_items
