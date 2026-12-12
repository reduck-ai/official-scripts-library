# Remove item from Onkyo USA cart

Automatically remove item from Onkyo USA cart on onkyousa.com. Remove one line from the cart of the Onkyo US store (onkyo.com, formerly onkyousa.com) in this browser, with no sign-in, as the Remove link of the cart page does. Takes the line's item_id or the product's SKU, as list_cart_items returns them. Returns the line removed and the lines left in the cart, with the cart totals. A line that is not in the cart is refused, with the lines the cart holds. The cart belongs to the browser: run it in the same browser as add_to_cart (for example as a sequential chain). Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/remove_from_cart
```

## Input

- `sku` (string, optional): The SKU of the product to remove (for example GX30ARCBCUU). Give item_id or sku.
- `item_id` (string, optional): The item_id of the cart line, as list_cart_items or add_to_cart returns it. Give item_id or sku.

## Output

- `items` (array, required): The cart lines after the removal.
- `removed` (object, required): The cart line the script removed.
- `item_count` (integer, required): The number of lines left in the cart.
- `cart_url` (string, optional): The cart page used.
- `currency` (string | null, optional): ISO code, USD. Null when the cart is empty.
- `grand_total` (number | null, optional): The total of the cart after the removal. Null when the cart is empty.

## FAQ

### What does "Remove item from Onkyo USA cart" do?

Remove one line from the cart of the Onkyo US store (onkyo.com, formerly onkyousa.com) in this browser, with no sign-in, as the Remove link of the cart page does. Takes the line's item_id or the product's SKU, as list_cart_items returns them. Returns the line removed and the lines left in the cart, with the cart totals. A line that is not in the cart is refused, with the lines the cart holds. The cart belongs to the browser: run it in the same browser as add_to_cart (for example as a sequential chain). Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically remove item from Onkyo USA cart on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/remove_from_cart

### Is there a onkyousa.com API to remove item from Onkyo USA cart?

You do not need one. "Remove item from Onkyo USA cart" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Optional: sku, item_id.

### What does it return?

It returns items, removed, cart_url, currency, item_count, grand_total.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It makes changes on onkyousa.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/remove_from_cart
