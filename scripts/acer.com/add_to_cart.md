# Add to cart in the Acer US store

Automatically add to cart in the Acer US store on acer.com. Put one product of the Acer US store (store.acer.com/en-us) in the cart of this browser, signed out, from its part number (sku, as search-products returns it) or its URL, with a quantity among those the store offers (1 by default). Returns the product added, the store's confirmation and the whole cart after the add: each line's item id, part number, title, URL, image, quantity and price with the text shown, plus the item count and subtotal. A part number the store does not find, a product the store does not sell now, or a quantity it does not offer is refused.

- Site: acer.com
- Address: `reduck/acer.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/add_to_cart
```

## Input

- `sku` (string, optional): The product's part number, for example UM.HX2AA.201 (sku of search-products or get-product). Give sku or url.
- `url` (string, optional): The product page URL on store.acer.com/en-us, for example the url of a search-products item.
- `quantity` (integer, optional): How many to add, among the quantities the store offers for the product (its menu, usually 1 to 5).

## Output

- `cart` (object, required)
- `added` (object, required)
- `message` (string | null, optional)
- `cart_line` (any, optional)

## FAQ

### What does "Add to cart in the Acer US store" do?

Put one product of the Acer US store (store.acer.com/en-us) in the cart of this browser, signed out, from its part number (sku, as search-products returns it) or its URL, with a quantity among those the store offers (1 by default). Returns the product added, the store's confirmation and the whole cart after the add: each line's item id, part number, title, URL, image, quantity and price with the text shown, plus the item count and subtotal. A part number the store does not find, a product the store does not sell now, or a quantity it does not offer is refused.

### How do I automatically add to cart in the Acer US store on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/add_to_cart

### Is there a acer.com API to add to cart in the Acer US store?

You do not need one. "Add to cart in the Acer US store" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity.

### What does it return?

It returns cart, added, message, cart_line.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It makes changes on acer.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/add_to_cart
