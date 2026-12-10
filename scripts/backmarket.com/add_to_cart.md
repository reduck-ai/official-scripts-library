# Add a Back Market US product to the cart

Automatically add a Back Market US product to the cart on backmarket.com. Puts one refurbished product of Back Market US (backmarket.com/en-us) in the cart of the browser, from its URL or id, in the condition of the URL or the one given (grade_value from get-product). Each call adds one unit, as the buy button of the page does. Returns the offer that went into the cart. Throws a user error when the product cannot be bought in that condition now.

- Site: backmarket.com
- Address: `reduck/backmarket.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/add_to_cart
```

## Input

- `id` (string, optional): The product id (UUID), as search-products and get-product return it.
- `url` (string, optional): A Back Market US product page. Give url or id.
- `grade` (string, optional): Condition to buy, by its grade_value from get-product options (9 Premium, 10 Excellent, 11 Good, 12 Fair). Omit for the grade in the URL, or the page default.

## Output

- `id` (string, required)
- `added` (boolean, required)
- `url` (string, optional)
- `listing_id` (string | null, optional): Back Market id of the offer that went into the cart.
- `grade_value` (string | null, optional)

## FAQ

### What does "Add a Back Market US product to the cart" do?

Puts one refurbished product of Back Market US (backmarket.com/en-us) in the cart of the browser, from its URL or id, in the condition of the URL or the one given (grade_value from get-product). Each call adds one unit, as the buy button of the page does. Returns the offer that went into the cart. Throws a user error when the product cannot be bought in that condition now.

### How do I automatically add a Back Market US product to the cart on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/add_to_cart

### Is there a backmarket.com API to add a Back Market US product to the cart?

You do not need one. "Add a Back Market US product to the cart" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Optional: id, url, grade.

### What does it return?

It returns id, url, added, listing_id, grade_value.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It makes changes on backmarket.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/add_to_cart
