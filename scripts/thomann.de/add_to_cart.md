# Add a product to the Thomann cart

Automatically add a product to the Thomann cart on thomann.de. Add a Thomann product to your basket and get the basket back, with prices in euros.

- Site: thomann.de
- Address: `reduck/thomann.de/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the article number, from the Thomann search or product scripts, and a quantity from 1 to 10. If the article is already in the basket, its quantity goes up. You get the new line and the full basket, with the data you need to remove a line later. If the article is unknown or Thomann refuses, you get Thomann's message and nothing is added. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thomann.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thomann.de/add_to_cart
```

## Input

- `article_number` (string, required): The Thomann article number, e.g. 281000.
- `quantity` (integer, optional): Units to add, 1 to 10.

## Output

- `cart` (object, required)
- `article_number` (string, required)
- `quantity_added` (integer, required)
- `name` (string | null, optional)
- `line_id` (string | null, optional)
- `line_price` (number | null, optional)
- `unit_price` (number | null, optional)
- `quantity_in_cart` (integer, optional)

## FAQ

### What does "Add a product to the Thomann cart" do?

Add a Thomann (thomann.de, Germany) product to the basket of this browser, as a guest, as the product page's add button does. Pass the article number (from Search Thomann products or Get Thomann product) and a quantity from 1 to 10. Adding an article already in the basket raises its quantity. Returns the line (line id, quantity, unit and line price in euros) and the basket afterwards, with each line's review_hash for Remove a product from the Thomann cart. An unknown article number, or Thomann's refusal, fails with Thomann's own message and adds nothing. Nothing is paid or ordered.

### How do I automatically add a product to the Thomann cart on thomann.de?

Ask an AI agent connected to Reduck to run reduck/thomann.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/add_to_cart

### Is there a thomann.de API to add a product to the Thomann cart?

You do not need one. "Add a product to the Thomann cart" drives the real thomann.de pages in a browser, so it works whether or not thomann.de offers an API for this.

### What information do I need to provide?

Required: article_number. Optional: quantity.

### What does it return?

It returns cart, name, line_id, line_price, unit_price, article_number, quantity_added, quantity_in_cart.

### Do I need to be logged in to thomann.de?

No. It only uses pages of thomann.de that are reachable without signing in.

### Does it change anything on thomann.de, or only read data?

It makes changes on thomann.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thomann.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thomann.de/add_to_cart
