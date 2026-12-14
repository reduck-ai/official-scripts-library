# Add refurbed.de offer to cart

Automatically add refurbed.de offer to cart on refurbed.de. Put one offer of refurbed.de, the German shop of refurbished tech, in the guest cart of the browser, from its URL (as get-product returns it, or a choice URL of its options), with a quantity. Returns the cart line of the offer after the add (name, variant, grade, battery, price in euros, quantity, delivery), the number of units in the cart, the order total and the service fee. An offer out of stock, or more units than the seller has, is refused. The cart is the one of the browser, not of an account.

- Site: refurbed.de
- Address: `reduck/refurbed.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/add_to_cart
```

## Input

- `url` (string, required): A refurbed.de product or offer page: https://www.refurbed.de/p/iphone-15/98158/?offer=20037044 (one offer, as get-product returns it in url or in its option choices) or https://www.refurbed.de/p/iphone-15/ (the offer the site picks).
- `quantity` (integer, optional): How many units of the offer to add.

## Output

- `url` (string, required): The page the offer was added from.
- `line` (object, required): The line of the offer in the cart after the add.
- `offer_id` (string, required): The offer that was added.
- `cart_count` (integer, required): The number of units the cart holds, all offers together.
- `total` (number | null, optional): In EUR, with the service fee.
- `total_text` (string | null, optional)
- `service_fee` (number | null, optional): In EUR.
- `service_fee_text` (string | null, optional)

## FAQ

### What does "Add refurbed.de offer to cart" do?

Put one offer of refurbed.de, the German shop of refurbished tech, in the guest cart of the browser, from its URL (as get-product returns it, or a choice URL of its options), with a quantity. Returns the cart line of the offer after the add (name, variant, grade, battery, price in euros, quantity, delivery), the number of units in the cart, the order total and the service fee. An offer out of stock, or more units than the seller has, is refused. The cart is the one of the browser, not of an account.

### How do I automatically add refurbed.de offer to cart on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/add_to_cart

### Is there a refurbed.de API to add refurbed.de offer to cart?

You do not need one. "Add refurbed.de offer to cart" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns url, line, total, offer_id, cart_count, total_text, service_fee, service_fee_text.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It makes changes on refurbed.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/add_to_cart
