# Remove refurbed.de offer from cart

Automatically remove refurbed.de offer from cart on refurbed.de. Remove one offer of refurbed.de, the German shop of refurbished tech, from the guest cart of this browser, with all its units, by its offer id or its URL (as list_cart_items and add_to_cart return them). Returns whether the offer was in the cart, how many units were removed, and the cart after the removal (its lines, unit count, order total and service fee). An offer that is not in the cart changes nothing and returns was_present false. The cart is the one of the browser, not of an account. Texts are in German.

- Site: refurbed.de
- Address: `reduck/refurbed.de/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/refurbed.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/refurbed.de/remove_from_cart
```

## Input

- `url` (string, optional): Instead of offer_id: the offer URL of the cart line, with its offer part, e.g. https://www.refurbed.de/p/ca-usbc-usbc/116821/?offer=4836498.
- `offer_id` (string, optional): The offer to remove, as list_cart_items or add_to_cart return it in offer_id, e.g. 4836498.

## Output

- `count` (integer, required): The number of units the cart holds after the removal.
- `empty` (boolean, required): True when the cart page says the cart is empty.
- `items` (array, required): The lines of the cart after the removal.
- `offer_id` (string, required): The offer that was asked.
- `was_present` (boolean, required): True when the cart held the offer before the call.
- `removed_quantity` (integer, required): The units of the offer the cart held and no longer holds; 0 when it was not in the cart.
- `total` (number | null, optional): In EUR. Null on an empty cart.
- `total_text` (string | null, optional)
- `service_fee` (number | null, optional): In EUR.
- `service_fee_text` (string | null, optional)

## FAQ

### What does "Remove refurbed.de offer from cart" do?

Remove one offer of refurbed.de, the German shop of refurbished tech, from the guest cart of this browser, with all its units, by its offer id or its URL (as list_cart_items and add_to_cart return them). Returns whether the offer was in the cart, how many units were removed, and the cart after the removal (its lines, unit count, order total and service fee). An offer that is not in the cart changes nothing and returns was_present false. The cart is the one of the browser, not of an account. Texts are in German.

### How do I automatically remove refurbed.de offer from cart on refurbed.de?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/remove_from_cart

### Is there a refurbed.de API to remove refurbed.de offer from cart?

You do not need one. "Remove refurbed.de offer from cart" drives the real refurbed.de pages in a browser, so it works whether or not refurbed.de offers an API for this.

### What information do I need to provide?

Optional: url, offer_id.

### What does it return?

It returns count, empty, items, total, offer_id, total_text, service_fee, was_present, removed_quantity, service_fee_text.

### Do I need to be logged in to refurbed.de?

No. It only uses pages of refurbed.de that are reachable without signing in.

### Does it change anything on refurbed.de, or only read data?

It makes changes on refurbed.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/refurbed.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/refurbed.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/refurbed.de/remove_from_cart
