# Add Tracfone accessory to cart

Automatically add Tracfone accessory to cart on tracfone.com. Put one Tracfone.com accessory (earbuds, chargers, cases, cables…) in the cart of this browser, no sign-in needed, from its page URL (https://www.tracfone.com/accessories/<slug>, as tracfone.com/search-products returns it in the accessories tab) or its slug, with a quantity: the cart line is set to that quantity, up to what the cart allows for the item (2 to 4). Returns the cart line after the add (item id, name, part number, quantity, price of one, allowed quantity, stock) and the cart's item count and subtotal in USD, every line included. An accessory out of stock is refused; so is a quantity above the cart's limit, after the line was added with 1. Phones are refused: Tracfone puts a phone in the cart only through its purchase-type and service-plan steps, which this script does not take.

- Site: tracfone.com
- Address: `reduck/tracfone.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/add_to_cart
```

## Input

- `url` (string, required): The accessory page URL (https://www.tracfone.com/accessories/<slug>) or its slug, for example moto-buds-2-wireless-earbuds.
- `quantity` (integer, optional): How many of the item the cart line holds after the add. At most the cart's limit for the item (often 4).

## Output

- `line` (object | null, required): The accessory's cart line after the add; null if it is not in the cart.
- `cart_count` (integer, required): The sum of the quantities of every cart line.
- `product_id` (string, required): Tracfone's product offering id of the accessory.
- `url` (string, optional): The accessory page.
- `currency` (string, optional)
- `subtotal` (number | null, optional): The cart's product subtotal before tax, every line included.

## FAQ

### What does "Add Tracfone accessory to cart" do?

Put one Tracfone.com accessory (earbuds, chargers, cases, cables…) in the cart of this browser, no sign-in needed, from its page URL (https://www.tracfone.com/accessories/<slug>, as tracfone.com/search-products returns it in the accessories tab) or its slug, with a quantity: the cart line is set to that quantity, up to what the cart allows for the item (2 to 4). Returns the cart line after the add (item id, name, part number, quantity, price of one, allowed quantity, stock) and the cart's item count and subtotal in USD, every line included. An accessory out of stock is refused; so is a quantity above the cart's limit, after the line was added with 1. Phones are refused: Tracfone puts a phone in the cart only through its purchase-type and service-plan steps, which this script does not take.

### How do I automatically add Tracfone accessory to cart on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/add_to_cart

### Is there a tracfone.com API to add Tracfone accessory to cart?

You do not need one. "Add Tracfone accessory to cart" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns url, line, currency, subtotal, cart_count, product_id.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It makes changes on tracfone.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/add_to_cart
