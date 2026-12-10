# Add an accessory to the AT&T cart

Automatically add an accessory to the AT&T cart on att.com. Put one accessory of AT&T's online store in the cart of this browser (no sign-in needed), from its product page URL as search-products, list_deals or get-product give it, with a quantity. When the item is already in the cart, the site's button reads "Update cart" and sets its quantity instead (action "updated"). Returns the cart afterwards: its id, every line (SKU, name, quantity, picture; AT&T keeps one line per unit), and the amount due today in USD. Phones, tablets and watches need a plan and a line choice, so their pages are refused.

- Site: att.com
- Address: `reduck/att.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/add_to_cart
```

## Input

- `url` (string, required): The accessory's page on www.att.com/buy/accessories/, as search-products, list_deals or get-product return it.
- `quantity` (integer, optional): How many to add.

## Output

- `items` (array, required): Every line of the cart after the add.
- `action` (string, required): "added": the item was not in the cart and the site's Add to cart button added it. "updated": the item was already in the cart, the site's button read "Update cart" and set its quantity to `quantity`.
- `sku_id` (string, required): SKU added.
- `quantity` (integer, required): Quantity sent with the add (or the update).
- `cart_id` (string | null, optional): Id of the cart.
- `due_today` (number | null, optional): Amount the cart says is due today, before tax, in USD.

## FAQ

### What does "Add an accessory to the AT&T cart" do?

Put one accessory of AT&T's online store in the cart of this browser (no sign-in needed), from its product page URL as search-products, list_deals or get-product give it, with a quantity. When the item is already in the cart, the site's button reads "Update cart" and sets its quantity instead (action "updated"). Returns the cart afterwards: its id, every line (SKU, name, quantity, picture; AT&T keeps one line per unit), and the amount due today in USD. Phones, tablets and watches need a plan and a line choice, so their pages are refused.

### How do I automatically add an accessory to the AT&T cart on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/add_to_cart

### Is there a att.com API to add an accessory to the AT&T cart?

You do not need one. "Add an accessory to the AT&T cart" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns items, action, sku_id, cart_id, quantity, due_today.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It makes changes on att.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/add_to_cart
