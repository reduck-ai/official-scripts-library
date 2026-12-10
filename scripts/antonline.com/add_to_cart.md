# Add to antonline.com cart

Automatically add to antonline.com cart on antonline.com. Put one antonline.com product in the cart of this browser (no sign-in), from its URL (as search-products, list_deals and get-product return it) or its brand and item id, with a quantity. The site adds the quantity to the line already in the cart for that item. Returns the product, the quantity added, its cart line after the add (quantity, unit price, line total) and the cart's item count and subtotal. It never checks out or pays. A product the site does not know is refused.

- Site: antonline.com
- Address: `reduck/antonline.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/add_to_cart
```

## Input

- `id` (string, optional): The antonline.com item number. Needs brand. Not with url.
- `url` (string, optional): The product's antonline.com URL, as search-products, list_deals and get-product return it.
- `brand` (string, optional): The brand as in the site's URLs (such as Sony or Lenovo). Only with id.
- `quantity` (integer, optional): How many to add.

## Output

- `id` (string, required)
- `line` (object, required): The item's line in the cart after the add.
- `cart_count` (integer | null, required): The count the site shows on its cart.
- `quantity_added` (integer, required)
- `url` (string, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `cart_subtotal` (number | null, optional): US dollars.

## FAQ

### What does "Add to antonline.com cart" do?

Put one antonline.com product in the cart of this browser (no sign-in), from its URL (as search-products, list_deals and get-product return it) or its brand and item id, with a quantity. The site adds the quantity to the line already in the cart for that item. Returns the product, the quantity added, its cart line after the add (quantity, unit price, line total) and the cart's item count and subtotal. It never checks out or pays. A product the site does not know is refused.

### How do I automatically add to antonline.com cart on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/add_to_cart

### Is there a antonline.com API to add to antonline.com cart?

You do not need one. "Add to antonline.com cart" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Optional: id, url, brand, quantity.

### What does it return?

It returns id, url, line, title, currency, cart_count, cart_subtotal, quantity_added.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It makes changes on antonline.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/add_to_cart
