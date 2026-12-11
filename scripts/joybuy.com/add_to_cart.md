# Add Joybuy product to cart

Automatically add Joybuy product to cart on joybuy.com. Add one product to the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr), from its product link or from store and product id, with a quantity. A variant (size, pack, colour) has its own product id: give the id of the variant. Returns the product's cart line after the add (name, quantity, unit price, line total after the store's promotions, maximum quantity) and the number of items in the cart. No sign-in is necessary.

- Site: joybuy.com
- Address: `reduck/joybuy.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/add_to_cart
```

## Input

- `url` (string, optional): Link to a product page of joybuy.co.uk, joybuy.de or joybuy.fr (a /dp/ link). When given, store and sku_id are not used.
- `store` (string, optional): The Joybuy store of sku_id.
- `sku_id` (string, optional): Product id in that store, e.g. 100873395 (the number at the end of a /dp/ link).
- `quantity` (integer, optional): How many to add. Only products whose page has a quantity picker take more than 1. The store caps each product at a maximum quantity (max_quantity in the output).

## Output

- `line` (object | null, required): The product's cart line after the add; null if the cart does not show it.
- `store` (string, required): The store the product was added in.
- `sku_id` (string, required): Product id that was added.
- `cart_count` (integer | null, required): Number of items in the cart, all products together.
- `quantity_added` (integer, required): The quantity sent to the cart by this call.
- `currency` (string, optional): Currency code of the prices: GBP for joybuy.co.uk, EUR for joybuy.de and joybuy.fr.

## FAQ

### What does "Add Joybuy product to cart" do?

Add one product to the guest cart of a Joybuy store (joybuy.co.uk, joybuy.de or joybuy.fr), from its product link or from store and product id, with a quantity. A variant (size, pack, colour) has its own product id: give the id of the variant. Returns the product's cart line after the add (name, quantity, unit price, line total after the store's promotions, maximum quantity) and the number of items in the cart. No sign-in is necessary.

### How do I automatically add Joybuy product to cart on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/add_to_cart

### Is there a joybuy.com API to add Joybuy product to cart?

You do not need one. "Add Joybuy product to cart" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Optional: url, store, sku_id, quantity.

### What does it return?

It returns line, store, sku_id, currency, cart_count, quantity_added.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It makes changes on joybuy.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/add_to_cart
