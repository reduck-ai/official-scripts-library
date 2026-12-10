# Add a Barnes & Noble product to the cart

Automatically add a Barnes & Noble product to the cart on barnesandnoble.com. Add one Barnes & Noble (barnesandnoble.com, US) product to the cart of the browser, from its URL or its EAN (each format has its own EAN), with a quantity. No sign-in is needed. Returns the EAN, the title, the quantity added and the quantity of the product in the cart after the add. A product the site does not sell online now is refused. Run cart scripts one at a time on one browser: two adds at once on the same cart wait for an answer that does not come.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/add_to_cart
```

## Input

- `ean` (string, optional): The 13-digit EAN (ISBN-13 for a book) of the product: the format to add (hardcover, paperback...) has its own EAN. Give url or ean.
- `url` (string, optional): The product URL, a barnesandnoble.com /w/ page (as get-product and search-products return it). Give url or ean.
- `quantity` (integer, optional): How many copies to add.

## Output

- `ean` (string, required)
- `url` (string, required)
- `quantity_added` (integer, required)
- `title` (string, optional)
- `cart_quantity` (integer | null, optional): The quantity of this product in the cart after the add, or null when the cart panel did not show it.

## FAQ

### What does "Add a Barnes & Noble product to the cart" do?

Add one Barnes & Noble (barnesandnoble.com, US) product to the cart of the browser, from its URL or its EAN (each format has its own EAN), with a quantity. No sign-in is needed. Returns the EAN, the title, the quantity added and the quantity of the product in the cart after the add. A product the site does not sell online now is refused. Run cart scripts one at a time on one browser: two adds at once on the same cart wait for an answer that does not come.

### How do I automatically add a Barnes & Noble product to the cart on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/add_to_cart

### Is there a barnesandnoble.com API to add a Barnes & Noble product to the cart?

You do not need one. "Add a Barnes & Noble product to the cart" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: ean, url, quantity.

### What does it return?

It returns ean, url, title, cart_quantity, quantity_added.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It makes changes on barnesandnoble.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/add_to_cart
