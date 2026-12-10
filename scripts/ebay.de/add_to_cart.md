# Add ebay.de item to cart

Automatically add ebay.de item to cart on ebay.de. Add an ebay.de Buy It Now item to this browser's cart by item id or listing link, with an optional quantity, as a guest or signed in. For a listing with variations (size, color), pass variation_id. Returns the item's cart lines after the add (title, seller, quantity, unit price and line total in euros), the cart's item count and subtotal, and how many units this run added. An item that is already in the cart fails with a message that says so, because eBay's item page adds no more units to it. A listing that does not exist, has ended, or sells only by auction fails with a message that says so. Never checks out. Runs on a paired browser or on a cloud browser with country DE.

- Site: ebay.de
- Address: `reduck/ebay.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/add_to_cart
```

## Input

- `product` (string, required): eBay item id (for example 227001977666) or listing link (https://www.ebay.de/itm/...), as search-products returns it.
- `quantity` (integer, optional): Number of units to add, 1 to 10.
- `variation_id` (string, optional): For a listing with variations (size, color), the variation to add: the var value of the listing link (ebay.de/itm/<id>?var=<variation_id>). Leave out otherwise.

## Output

- `name` (string | null, required)
- `added` (integer, required): Units this run added. Lower than quantity when the seller has fewer units left.
- `count` (integer, required): Total quantity in the cart.
- `lines` (array, required): Every line of the cart after the add.
- `total` (number | null, required): Cart subtotal eBay shows, in euros.
- `productId` (string, required): eBay item id added.
- `offerId` (string | null, optional): Variation added, for a multi-variation listing; null otherwise.

## FAQ

### What does "Add ebay.de item to cart" do?

Add an ebay.de Buy It Now item to this browser's cart by item id or listing link, with an optional quantity, as a guest or signed in. For a listing with variations (size, color), pass variation_id. Returns the item's cart lines after the add (title, seller, quantity, unit price and line total in euros), the cart's item count and subtotal, and how many units this run added. An item that is already in the cart fails with a message that says so, because eBay's item page adds no more units to it. A listing that does not exist, has ended, or sells only by auction fails with a message that says so. Never checks out. Runs on a paired browser or on a cloud browser with country DE.

### How do I automatically add ebay.de item to cart on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/add_to_cart

### Is there a ebay.de API to add ebay.de item to cart?

You do not need one. "Add ebay.de item to cart" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity, variation_id.

### What does it return?

It returns name, added, count, lines, total, offerId, productId.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It makes changes on ebay.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/add_to_cart
