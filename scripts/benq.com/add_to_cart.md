# Add a product to the BenQ US cart

Automatically add a product to the BenQ US cart on benq.com. Put one unit of a product of the BenQ US store (benq.com/en-us) in the browser's cart, as the product's Add to Cart button does, without sign-in (a guest cart). Takes the URL of the product page, as list_deals, search-products and get-product give it. Returns the item added and the cart after it: each item's SKU, name, price, quantity and subtotal, and the cart total. Adding a product that is already in the cart raises its quantity. A product the store does not sell online now (out of stock, Notify Me) is refused and nothing is added. The buy page offers no quantity or option choice; the add-ons it suggests are not added.

- Site: benq.com
- Address: `reduck/benq.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/add_to_cart
```

## Input

- `url` (string, required): The URL of a benq.com/en-us product page (or its buy page), for example https://www.benq.com/en-us/projector/home-projectors/th671st.html.

## Output

- `added` (object, required)
- `items` (array, required)
- `cart_url` (string, required)
- `total` (number | null, optional)
- `total_text` (string | null, optional)

## FAQ

### What does "Add a product to the BenQ US cart" do?

Put one unit of a product of the BenQ US store (benq.com/en-us) in the browser's cart, as the product's Add to Cart button does, without sign-in (a guest cart). Takes the URL of the product page, as list_deals, search-products and get-product give it. Returns the item added and the cart after it: each item's SKU, name, price, quantity and subtotal, and the cart total. Adding a product that is already in the cart raises its quantity. A product the store does not sell online now (out of stock, Notify Me) is refused and nothing is added. The buy page offers no quantity or option choice; the add-ons it suggests are not added.

### How do I automatically add a product to the BenQ US cart on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/add_to_cart

### Is there a benq.com API to add a product to the BenQ US cart?

You do not need one. "Add a product to the BenQ US cart" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns added, items, total, cart_url, total_text.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It makes changes on benq.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/add_to_cart
