# Add Total Wireless accessory to cart

Automatically add Total Wireless accessory to cart on totalwireless.com. Put one Total Wireless (totalwireless.com) accessory (cases, chargers, earbuds, cables…) in the cart of this browser, no sign-in needed, from its page URL (https://www.totalwireless.com/buy/accessories/<slug>, as totalwireless.com/search-products returns it in the accessories tab) or its path (accessories/<slug>), with the page's own Add to cart: one more of it each call. Returns the accessory's cart line after the add (item id, name, part number, quantity, price of one, allowed quantity, image) and the number of items the cart holds. An accessory out of stock is refused. Phones are refused: Total Wireless puts a phone in the cart only with an offer and a plan, which this script does not choose.

- Site: totalwireless.com
- Address: `reduck/totalwireless.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/totalwireless.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/add_to_cart
```

## Input

- `url` (string, required): The accessory page URL (https://www.totalwireless.com/buy/accessories/<slug>) or its path (accessories/<slug>).

## Output

- `line` (object | null, required): The accessory's cart line after the add; null if the cart does not list it.
- `cart_count` (integer | null, required): The number of items the cart page states it holds.
- `part_number` (string, required): The part number the page added.
- `url` (string, optional): The accessory page.
- `currency` (string, optional): USD.

## FAQ

### What does "Add Total Wireless accessory to cart" do?

Put one Total Wireless (totalwireless.com) accessory (cases, chargers, earbuds, cables…) in the cart of this browser, no sign-in needed, from its page URL (https://www.totalwireless.com/buy/accessories/<slug>, as totalwireless.com/search-products returns it in the accessories tab) or its path (accessories/<slug>), with the page's own Add to cart: one more of it each call. Returns the accessory's cart line after the add (item id, name, part number, quantity, price of one, allowed quantity, image) and the number of items the cart holds. An accessory out of stock is refused. Phones are refused: Total Wireless puts a phone in the cart only with an offer and a plan, which this script does not choose.

### How do I automatically add Total Wireless accessory to cart on totalwireless.com?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/add_to_cart

### Is there a totalwireless.com API to add Total Wireless accessory to cart?

You do not need one. "Add Total Wireless accessory to cart" drives the real totalwireless.com pages in a browser, so it works whether or not totalwireless.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, line, currency, cart_count, part_number.

### Do I need to be logged in to totalwireless.com?

No. It only uses pages of totalwireless.com that are reachable without signing in.

### Does it change anything on totalwireless.com, or only read data?

It makes changes on totalwireless.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/totalwireless.com/add_to_cart
