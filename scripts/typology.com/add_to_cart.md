# Add to Typology cart

Automatically add to Typology cart on typology.com. Puts one product of Typology's French store (www.typology.com, EUR) in the cart of the browser, with no sign-in: the size or shade given by its GTIN (from typology.com/get-product), else the variant the page selects. The page adds one item per click and has no quantity field: a second call on the same browser raises the quantity of the line. Returns the cart line of the item (name, variant, quantity, unit price, line total, picture) and the cart (id, number of lines and items, subtotal, shipping, total) as the site answers the add. A variant the product does not have, or an item out of stock or not for sale, is refused with a message.

- Site: typology.com
- Address: `reduck/typology.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/typology.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/typology.com/add_to_cart
```

## Input

- `url` (string, required): Page of a product or bundle of www.typology.com, as typology.com/get-product and typology.com/search-products return it, for example https://www.typology.com/products/serum-teinte. A ?variant=<GTIN> in it selects that variant.
- `variant` (string, optional): GTIN of the size or shade to add, from variants of typology.com/get-product. Omit it to add the variant the page selects (the one of the URL, else the first).

## Output

- `url` (string, required)
- `cart` (object, required)
- `added` (object, required): The cart line of the product after the add.

## FAQ

### What does "Add to Typology cart" do?

Puts one product of Typology's French store (www.typology.com, EUR) in the cart of the browser, with no sign-in: the size or shade given by its GTIN (from typology.com/get-product), else the variant the page selects. The page adds one item per click and has no quantity field: a second call on the same browser raises the quantity of the line. Returns the cart line of the item (name, variant, quantity, unit price, line total, picture) and the cart (id, number of lines and items, subtotal, shipping, total) as the site answers the add. A variant the product does not have, or an item out of stock or not for sale, is refused with a message.

### How do I automatically add to Typology cart on typology.com?

Ask an AI agent connected to Reduck to run reduck/typology.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/add_to_cart

### Is there a typology.com API to add to Typology cart?

You do not need one. "Add to Typology cart" drives the real typology.com pages in a browser, so it works whether or not typology.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: variant.

### What does it return?

It returns url, cart, added.

### Do I need to be logged in to typology.com?

No. It only uses pages of typology.com that are reachable without signing in.

### Does it change anything on typology.com, or only read data?

It makes changes on typology.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/typology.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/typology.com/add_to_cart
