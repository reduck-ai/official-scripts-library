# Add a Crutchfield product to the cart

Automatically add a Crutchfield product to the cart on crutchfield.com. Put one Crutchfield.com product in the cart of this browser, from its link or its item number (one variant: the item number of the color or finish wanted, as Get a Crutchfield product lists them), with a quantity, as the product page's add button does. Works signed out. Returns the item added, its title, the quantity sent, and what Crutchfield answers: the cart's item count and total after the add, and its messages (for example a quantity limit). A link that is not a Crutchfield product page, or an item number Crutchfield does not know, fails with an error that says so.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/add_to_cart
```

## Input

- `sku` (string, optional): Crutchfield item number of the variant to add, e.g. 109FLIP7BK. Give url or sku.
- `url` (string, optional): Link of the Crutchfield product page of the variant to add. Give url or sku.
- `quantity` (integer, optional): How many to add.

## Output

- `sku` (string, required): Crutchfield item number added.
- `quantity` (integer, required): Quantity sent with the add.
- `cart_count` (integer, required): Number of items Crutchfield counts in the cart after the add.
- `url` (string, optional): Link of the product page.
- `title` (string | null, optional): Product title.
- `currency` (string, optional): USD.
- `messages` (array, optional): Messages Crutchfield answers with the add (a quantity limit, an item not available).
- `cart_total` (number | null, optional): Cart total in US dollars after the add, as Crutchfield answers it.

## FAQ

### What does "Add a Crutchfield product to the cart" do?

Put one Crutchfield.com product in the cart of this browser, from its link or its item number (one variant: the item number of the color or finish wanted, as Get a Crutchfield product lists them), with a quantity, as the product page's add button does. Works signed out. Returns the item added, its title, the quantity sent, and what Crutchfield answers: the cart's item count and total after the add, and its messages (for example a quantity limit). A link that is not a Crutchfield product page, or an item number Crutchfield does not know, fails with an error that says so.

### How do I automatically add a Crutchfield product to the cart on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/add_to_cart

### Is there a crutchfield.com API to add a Crutchfield product to the cart?

You do not need one. "Add a Crutchfield product to the cart" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity.

### What does it return?

It returns sku, url, title, currency, messages, quantity, cart_count, cart_total.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It makes changes on crutchfield.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/add_to_cart
