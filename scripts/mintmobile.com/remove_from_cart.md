# Remove a bundle from the Mint Mobile cart

Automatically remove a bundle from the Mint Mobile cart on mintmobile.com. Remove one device bundle (the device and the plan sold with it) from the cart of this browser on mintmobile.com, no sign-in needed: the bundle by its bundle_id, as list_cart_items or add_to_cart return it. Returns the bundle removed and the cart as the site holds it after the removal: its lines, subtotal and bundle count. A bundle_id the cart does not hold is refused, and names what the cart holds. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: a cart belongs to one browser.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/remove_from_cart
```

## Input

- `bundle_id` (string, required): The bundle_id of the lines to remove, from list_cart_items or add_to_cart.

## Output

- `items` (array, required)
- `removed` (array, required)
- `subtotal` (number | null, required)
- `count` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Remove a bundle from the Mint Mobile cart" do?

Remove one device bundle (the device and the plan sold with it) from the cart of this browser on mintmobile.com, no sign-in needed: the bundle by its bundle_id, as list_cart_items or add_to_cart return it. Returns the bundle removed and the cart as the site holds it after the removal: its lines, subtotal and bundle count. A bundle_id the cart does not hold is refused, and names what the cart holds. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), in the same browser as add_to_cart: a cart belongs to one browser.

### How do I automatically remove a bundle from the Mint Mobile cart on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/remove_from_cart

### Is there a mintmobile.com API to remove a bundle from the Mint Mobile cart?

You do not need one. "Remove a bundle from the Mint Mobile cart" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Required: bundle_id.

### What does it return?

It returns count, items, removed, currency, subtotal.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It makes changes on mintmobile.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/remove_from_cart
