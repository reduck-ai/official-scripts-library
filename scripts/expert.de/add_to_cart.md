# Add a product to the expert.de cart

Automatically add a product to the expert.de cart on expert.de. Puts one product of expert.de, the German electronics shop, in the cart of the browser (no sign-in), from its URL or its webcode, with a quantity and an optional protection plan of the product page (none by default). Returns the cart line that holds it (its id, quantity and unit price) and the cart's item count and subtotal in EUR. A product the store of the browser does not sell online (the page offers only a price request or a reservation) fails with an error that says so.

- Site: expert.de
- Address: `reduck/expert.de/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/add_to_cart
```

## Input

- `url` (string, optional): The page of an expert.de product, as search-products, list_deals or get-product return it (…/<webcode>-<name>.html). Give url or webcode.
- `webcode` (string, optional): The expert webcode of the product, for example 12940237730. Give url or webcode.
- `quantity` (integer, optional): How many items to add.
- `protection_plan` (string, optional): The device protection to add with the product, by the code the product page offers (for example GERAETESCHUTZ_BASIS_2021), or none. A code the page does not offer fails with the list of the codes it offers.

## Output

- `webcode` (string, required): The webcode of the product added.
- `currency` (string, required): ISO 4217 code (EUR).
- `article_id` (string, required): The article id of the site (e_<n>).
- `unit_price` (number, required): The gross price of one item in the cart, in currency.
- `cart_item_id` (string, required): The id of the cart line that holds the product.
- `line_quantity` (integer, required): The quantity of the cart line after the add; more than added_quantity when the cart already held the product.
- `added_quantity` (integer, required)
- `cart_item_count` (integer, required): The number of items in the cart after the add, all lines together.
- `protection_plan` (string | null, required): The code of the protection plan added with the product; null when none.
- `name` (string | null, optional)
- `cart_subtotal` (number | null, optional): The total of the cart's products, gross, in currency, before shipping and protection plans.
- `delivery_days_max` (integer | null, optional)
- `delivery_days_min` (integer | null, optional)

## FAQ

### What does "Add a product to the expert.de cart" do?

Puts one product of expert.de, the German electronics shop, in the cart of the browser (no sign-in), from its URL or its webcode, with a quantity and an optional protection plan of the product page (none by default). Returns the cart line that holds it (its id, quantity and unit price) and the cart's item count and subtotal in EUR. A product the store of the browser does not sell online (the page offers only a price request or a reservation) fails with an error that says so.

### How do I automatically add a product to the expert.de cart on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/add_to_cart

### Is there a expert.de API to add a product to the expert.de cart?

You do not need one. "Add a product to the expert.de cart" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Optional: url, webcode, quantity, protection_plan.

### What does it return?

It returns name, webcode, currency, article_id, unit_price, cart_item_id, cart_subtotal, line_quantity, added_quantity, cart_item_count, protection_plan, delivery_days_max, delivery_days_min.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It makes changes on expert.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/add_to_cart
