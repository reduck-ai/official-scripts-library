# Add BuyDig product to cart

Automatically add BuyDig product to cart on buydig.com. Add a BuyDig.com product to the cart of this browser (no sign-in needed) from its SKU or URL, with a quantity (the page offers 1 to 10) and, optionally, one of the protection plans its page offers, by the plan's code. Returns the quantity the site added, the product's cart line, the plan's cart line, every line of the cart, the item count and the subtotal. A product with no Add To Cart button (sold out) and a plan or quantity the page does not offer are refused with what the page offers.

- Site: buydig.com
- Address: `reduck/buydig.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/add_to_cart
```

## Input

- `sku` (string, optional): BuyDig's item code, as get-product and search-products return it. Use it or url.
- `url` (string, optional): The product's buydig.com URL (/shop/product/<SKU>/...). Use it or sku.
- `quantity` (integer, optional): How many to add, as the page's quantity picker offers (1 to 10).
- `protection_plan` (string, optional): Code of a protection plan the product page offers, e.g. SQTRDCE0349N2B. Omit for none.

## Output

- `sku` (string, required)
- `items` (array, required)
- `line` (any, optional): The product's line in the cart after the add; null if the cart does not list it.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `cart_count` (integer | null, optional)
- `subtotal_text` (string | null, optional)
- `quantity_added` (integer | null, optional)
- `protection_plan` (any, optional): The plan's line in the cart, when a plan was asked.

## FAQ

### What does "Add BuyDig product to cart" do?

Add a BuyDig.com product to the cart of this browser (no sign-in needed) from its SKU or URL, with a quantity (the page offers 1 to 10) and, optionally, one of the protection plans its page offers, by the plan's code. Returns the quantity the site added, the product's cart line, the plan's cart line, every line of the cart, the item count and the subtotal. A product with no Add To Cart button (sold out) and a plan or quantity the page does not offer are refused with what the page offers.

### How do I automatically add BuyDig product to cart on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/add_to_cart

### Is there a buydig.com API to add BuyDig product to cart?

You do not need one. "Add BuyDig product to cart" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, quantity, protection_plan.

### What does it return?

It returns sku, line, items, currency, subtotal, cart_count, subtotal_text, quantity_added, protection_plan.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It makes changes on buydig.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/add_to_cart
