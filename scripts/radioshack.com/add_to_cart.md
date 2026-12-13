# Add a RadioShack product to the cart

Automatically add a RadioShack product to the cart on radioshack.com. Add one RadioShack product to the cart of the browser, from its product page link (as radioshack.com/search-products, list_deals and get-product return it), with a quantity. No sign-in is needed. Returns the product line of the cart after the add (cart item id, quantity, unit price, title, picture), the number of units in the cart, its subtotal and the site confirmation text. A product that is out of stock, or a quantity the site refuses, gives an error with the reason the site shows. Products with options to choose (size, colour, bundle) are not supported. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US.

- Site: radioshack.com
- Address: `reduck/radioshack.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/add_to_cart
```

## Input

- `url` (string, required): The link of a RadioShack product page, as radioshack.com/search-products, list_deals and get-product return it.
- `quantity` (integer, optional): How many units to add.

## Output

- `line` (object, required): The product's line in the cart after the add.
- `product_id` (string, required): RadioShack's id of the product that was added.
- `message` (string | null, optional): The confirmation text the site shows after the add.
- `currency` (string | null, optional): Currency code of the prices, such as USD.
- `subtotal` (number | null, optional)
- `cart_count` (integer | null, optional): The number of units in the cart, as the cart icon counts them.
- `quantity_added` (integer, optional): The quantity this run added.

## FAQ

### What does "Add a RadioShack product to the cart" do?

Add one RadioShack product to the cart of the browser, from its product page link (as radioshack.com/search-products, list_deals and get-product return it), with a quantity. No sign-in is needed. Returns the product line of the cart after the add (cart item id, quantity, unit price, title, picture), the number of units in the cart, its subtotal and the site confirmation text. A product that is out of stock, or a quantity the site refuses, gives an error with the reason the site shows. Products with options to choose (size, colour, bundle) are not supported. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US.

### How do I automatically add a RadioShack product to the cart on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/add_to_cart

### Is there a radioshack.com API to add a RadioShack product to the cart?

You do not need one. "Add a RadioShack product to the cart" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity.

### What does it return?

It returns line, message, currency, subtotal, cart_count, product_id, quantity_added.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It makes changes on radioshack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/add_to_cart
