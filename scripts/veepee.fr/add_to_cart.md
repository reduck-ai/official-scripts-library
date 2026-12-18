# Add to Veepee cart

Automatically add to Veepee cart on veepee.fr. Add one size or model of a Veepee product to your cart, then see the cart.

- Site: veepee.fr
- Address: `reduck/veepee.fr/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to hold a product during a Veepee sale. Give it the product link and the option id from Get Veepee product, with a quantity from 1 to 5. It adds the item as you. Veepee holds cart items for a limited time, and nothing is ordered. It needs a browser signed in to veepee.fr.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/veepee.fr/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/veepee.fr/add_to_cart
```

## Input

- `url` (string, required): The product's link as Search Veepee products returns it (https://www.veepee.fr/gr/product/<sale id>/<product id>).
- `quantity` (integer, optional)
- `option_id` (string, optional): The size or model to add, as Get Veepee product returns it. Needed when the product has more than one.

## Output

- `added` (object, required)
- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, optional)
- `expires_at` (string | null, optional)

## FAQ

### What does "Add to Veepee cart" do?

Add one size or model of a veepee.fr product to the signed-in member's cart, in a quantity from 1 to 5, then return the cart. Takes the product link and the option_id that Get Veepee product returns. Veepee holds cart items for a limited time; nothing is ordered.

### How do I automatically add to Veepee cart on veepee.fr?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/add_to_cart

### Is there a veepee.fr API to add to Veepee cart?

You do not need one. "Add to Veepee cart" drives the real veepee.fr pages in a browser, so it works whether or not veepee.fr offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity, option_id.

### What does it return?

It returns added, count, lines, total, expires_at.

### Do I need to be logged in to veepee.fr?

Yes. It acts as you on veepee.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for veepee.fr.

### Does it change anything on veepee.fr, or only read data?

It makes changes on veepee.fr, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/veepee.fr/add_to_cart
