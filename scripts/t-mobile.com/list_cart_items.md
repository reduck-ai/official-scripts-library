# List the items in the T-Mobile cart

Automatically list the items in the T-Mobile cart on t-mobile.com. List the items in the T-Mobile online store cart of the browser, with no sign-in, as add_to_cart fills it: for each cart entry its id (the one remove_from_cart takes), SKU, name, colour, quantity, price due today, full price before the promotion, monthly installment when paid monthly, payment option and promotions, plus the cart's item count and its totals due today and monthly in USD. An empty cart returns an empty list. The cart keeps one entry per unit of an accessory. A cart holding a phone, tablet or watch with its line fails with an error, as those are not read.

- Site: t-mobile.com
- Address: `reduck/t-mobile.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/t-mobile.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The entries of the cart, in the cart's order (one per unit of an accessory).
- `currency` (string, optional): Currency of every price: USD.
- `due_today` (number | null, optional): Cart total due today after promotions, before tax, in USD.
- `cart_count` (integer | null, optional): Number of items in the cart, as the site counts them.
- `monthly_total` (number | null, optional): Cart total per month, in USD.
- `due_today_before_discount` (number | null, optional): Cart total due today before promotions, in USD.

## FAQ

### What does "List the items in the T-Mobile cart" do?

List the items in the T-Mobile online store cart of the browser, with no sign-in, as add_to_cart fills it: for each cart entry its id (the one remove_from_cart takes), SKU, name, colour, quantity, price due today, full price before the promotion, monthly installment when paid monthly, payment option and promotions, plus the cart's item count and its totals due today and monthly in USD. An empty cart returns an empty list. The cart keeps one entry per unit of an accessory. A cart holding a phone, tablet or watch with its line fails with an error, as those are not read.

### How do I automatically list the items in the T-Mobile cart on t-mobile.com?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_cart_items

### Is there a t-mobile.com API to list the items in the T-Mobile cart?

You do not need one. "List the items in the T-Mobile cart" drives the real t-mobile.com pages in a browser, so it works whether or not t-mobile.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, due_today, cart_count, monthly_total, due_today_before_discount.

### Do I need to be logged in to t-mobile.com?

No. It only uses pages of t-mobile.com that are reachable without signing in.

### Does it change anything on t-mobile.com, or only read data?

It only reads. It looks things up on t-mobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/t-mobile.com/list_cart_items
