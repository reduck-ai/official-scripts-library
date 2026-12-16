# Add a smartport.de product to the cart

Automatically add a smartport.de product to the cart on smartport.de. Puts one offer of a product of the German smartport store (smartport.de opens it at smartport.com/en-de) in the cart of the browser, with no sign-in needed. Pass the offer's link with its ?variant= (from search-products, list_deals, or get-product's offers). Each call adds one item: the product page has no quantity picker, so a second call on the same offer raises the line's quantity. Returns the offer's cart line (product, options, quantity, price, total, picture), the number of items in the cart and its subtotal in EUR. A sold-out offer, or a link without ?variant=, is refused with a message that says why.

- Site: smartport.de
- Address: `reduck/smartport.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/add_to_cart
```

## Input

- `url` (string, required): The link of the offer to add, with its ?variant= (the url of an item of search-products or list_deals, or of get-product with an offer's variant_id).

## Output

- `line` (object | null, required): The cart line of the offer after the add; null if the cart the shop returned does not hold it.
- `cart_count` (integer, required)
- `variant_id` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)

## FAQ

### What does "Add a smartport.de product to the cart" do?

Puts one offer of a product of the German smartport store (smartport.de opens it at smartport.com/en-de) in the cart of the browser, with no sign-in needed. Pass the offer's link with its ?variant= (from search-products, list_deals, or get-product's offers). Each call adds one item: the product page has no quantity picker, so a second call on the same offer raises the line's quantity. Returns the offer's cart line (product, options, quantity, price, total, picture), the number of items in the cart and its subtotal in EUR. A sold-out offer, or a link without ?variant=, is refused with a message that says why.

### How do I automatically add a smartport.de product to the cart on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/add_to_cart

### Is there a smartport.de API to add a smartport.de product to the cart?

You do not need one. "Add a smartport.de product to the cart" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns line, currency, subtotal, cart_count, variant_id.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It makes changes on smartport.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/add_to_cart
