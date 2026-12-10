# Add a Back Market Germany product to the cart

Automatically add a Back Market Germany product to the cart on backmarket.de. Puts one product of Back Market Germany (backmarket.de) in the cart of the browser, from its link or id, with the buy button of its page: the grade of the link (l parameter) picks the offer and the seller. With quantity, it then sets the cart line to that many units with the quantity picker of the cart, up to what the seller sells. Returns the line added (offer id, product id, name, seller, condition, quantity, its maximum, unit and line price in EUR) and the whole cart afterwards, with the item count, the items total, the service fee and the total. Works as a guest, with no account: the cart lives in the browser, so lines added before stay. Nothing is ordered or paid. A product with no offer in that grade, or a quantity above what the seller sells, fails with a user error.

- Site: backmarket.de
- Address: `reduck/backmarket.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/add_to_cart
```

## Input

- `link` (string, required): A product page link on www.backmarket.de, as search-products, list_deals or get-product return it (its l parameter picks the grade, and so the offer and the seller), or the product id.
- `quantity` (integer, optional): How many units of the offer the cart holds afterwards, 1 to 9. A cart that already holds more keeps them.

## Output

- `added` (boolean, required)
- `count` (number, required): Units in the cart.
- `lines` (array, required): Every line of the cart afterwards, lines added before included.
- `offerId` (string, required): The offer that went into the cart: the one the page shows for the grade of the link.
- `productId` (string, required)
- `line` (object, optional): The cart line of the offer added, as the cart holds it afterwards.
- `name` (string | null, optional)
- `total` (number | null, optional): What the order costs, with the service fee and the delivery, in EUR.
- `currency` (string | null, optional)
- `itemsTotal` (number | null, optional): The price of the items, in EUR.
- `serviceFee` (number | null, optional): The service fee of the order, in EUR.

## FAQ

### What does "Add a Back Market Germany product to the cart" do?

Puts one product of Back Market Germany (backmarket.de) in the cart of the browser, from its link or id, with the buy button of its page: the grade of the link (l parameter) picks the offer and the seller. With quantity, it then sets the cart line to that many units with the quantity picker of the cart, up to what the seller sells. Returns the line added (offer id, product id, name, seller, condition, quantity, its maximum, unit and line price in EUR) and the whole cart afterwards, with the item count, the items total, the service fee and the total. Works as a guest, with no account: the cart lives in the browser, so lines added before stay. Nothing is ordered or paid. A product with no offer in that grade, or a quantity above what the seller sells, fails with a user error.

### How do I automatically add a Back Market Germany product to the cart on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/add_to_cart

### Is there a backmarket.de API to add a Back Market Germany product to the cart?

You do not need one. "Add a Back Market Germany product to the cart" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Required: link. Optional: quantity.

### What does it return?

It returns line, name, added, count, lines, total, offerId, currency, productId, itemsTotal, serviceFee.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It makes changes on backmarket.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/add_to_cart
