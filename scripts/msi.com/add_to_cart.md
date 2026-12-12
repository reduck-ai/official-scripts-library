# Add to cart in the MSI US store

Automatically add to cart in the MSI US store on msi.com. Put one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) in the cart of this browser, signed out, from its product id (as search-products, list_deals and get-product return it), with the purchase options the product page offers (option and choice ids from get-product). The product page adds one unit, as this script does. Returns the product, the options chosen, the store's confirmation and the cart total it shows. A product that is out of stock, a missing required option or a choice the product does not offer is refused, and an unknown product id is refused.

- Site: msi.com
- Address: `reduck/msi.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/msi.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/msi.com/add_to_cart
```

## Input

- `product_id` (string, required): The store's product id, for example 1708 (product_id of search-products, list_deals or get-product).
- `options` (array, optional): One choice per option of the product, from the options of get-product: the option id and the choice id (value). Required options must be given.

## Output

- `added` (boolean, required)
- `product_id` (string, required)
- `url` (string, optional)
- `title` (string | null, optional)
- `message` (string | null, optional)
- `options` (array, optional)
- `quantity` (integer, optional)
- `cart_total_text` (string | null, optional)

## FAQ

### What does "Add to cart in the MSI US store" do?

Put one product of the MSI US official store (us-store.msi.com, the shop of msi.com in the United States) in the cart of this browser, signed out, from its product id (as search-products, list_deals and get-product return it), with the purchase options the product page offers (option and choice ids from get-product). The product page adds one unit, as this script does. Returns the product, the options chosen, the store's confirmation and the cart total it shows. A product that is out of stock, a missing required option or a choice the product does not offer is refused, and an unknown product id is refused.

### How do I automatically add to cart in the MSI US store on msi.com?

Ask an AI agent connected to Reduck to run reduck/msi.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/add_to_cart

### Is there a msi.com API to add to cart in the MSI US store?

You do not need one. "Add to cart in the MSI US store" drives the real msi.com pages in a browser, so it works whether or not msi.com offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: options.

### What does it return?

It returns url, added, title, message, options, quantity, product_id, cart_total_text.

### Do I need to be logged in to msi.com?

No. It only uses pages of msi.com that are reachable without signing in.

### Does it change anything on msi.com, or only read data?

It makes changes on msi.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/msi.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/msi.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/msi.com/add_to_cart
