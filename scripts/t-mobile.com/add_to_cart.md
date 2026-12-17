# Add a T-Mobile accessory to the cart

Automatically add a T-Mobile accessory to the cart on t-mobile.com. Put one accessory of T-Mobile's online store (a case, charger, screen protector, headphones...) in the cart of the browser, with no sign-in, from its product page URL as search-products and get-product return it. Takes the quantity (the page allows 1 to 3) and, when the page offers the choice, the payment option (pay monthly or pay in full; an accessory-only cart is paid in full). Delivery is the site's default, shipping to an address. Returns the SKU added, the quantity added, the cart's entries for that SKU with their price, full price and payment option as the cart states them, and the cart's totals due today and monthly. Phones, tablets and watches go through a plan flow and are not covered: their URL is refused. Run it on your own browser: on a managed browser the product page does not load its prices.

- Site: t-mobile.com
- Address: `reduck/t-mobile.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/t-mobile.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/add_to_cart
```

## Input

- `url` (string, required): The accessory's page on www.t-mobile.com, such as https://www.t-mobile.com/accessory/<name>?sku=<sku>, as search-products and get-product return it. Its sku parameter selects the colour; without it, the page's default variant is added.
- `quantity` (integer, optional): How many to add, as the page's quantity picker allows (1 to 3).
- `payment_option` (string, optional): Pay monthly or Pay in full, when the page offers the choice. Omit it to keep the option the page selects. The cart can still change it: an accessory-only cart is paid in full.

## Output

- `sku` (string, required): SKU (UPC) of the variant the site added.
- `url` (string, required): The product page the item was added from.
- `items` (array, required): The cart's entries for this SKU after the add (the cart keeps one entry per unit).
- `quantity_added` (integer, required): Number of units this run added.
- `name` (string | null, optional): Name of the product, as the cart shows it.
- `color` (string | null, optional): Colour of the variant.
- `currency` (string, optional): Currency of every price: USD.
- `due_today` (number | null, optional): Cart total due today after promotions, before tax, in USD.
- `image_url` (string | null, optional): Picture of the variant.
- `monthly_total` (number | null, optional): Cart total per month, in USD.
- `quantity_in_cart` (integer, optional): Units of this SKU in the cart after the add, this run's and earlier ones.
- `due_today_before_discount` (number | null, optional): Cart total due today before promotions, in USD.

## FAQ

### What does "Add a T-Mobile accessory to the cart" do?

Put one accessory of T-Mobile's online store (a case, charger, screen protector, headphones...) in the cart of the browser, with no sign-in, from its product page URL as search-products and get-product return it. Takes the quantity (the page allows 1 to 3) and, when the page offers the choice, the payment option (pay monthly or pay in full; an accessory-only cart is paid in full). Delivery is the site's default, shipping to an address. Returns the SKU added, the quantity added, the cart's entries for that SKU with their price, full price and payment option as the cart states them, and the cart's totals due today and monthly. Phones, tablets and watches go through a plan flow and are not covered: their URL is refused. Run it on your own browser: on a managed browser the product page does not load its prices.

### How do I automatically add a T-Mobile accessory to the cart on t-mobile.com?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/add_to_cart

### Is there a t-mobile.com API to add a T-Mobile accessory to the cart?

You do not need one. "Add a T-Mobile accessory to the cart" drives the real t-mobile.com pages in a browser, so it works whether or not t-mobile.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: quantity, payment_option.

### What does it return?

It returns sku, url, name, color, items, currency, due_today, image_url, monthly_total, quantity_added, quantity_in_cart, due_today_before_discount.

### Do I need to be logged in to t-mobile.com?

No. It only uses pages of t-mobile.com that are reachable without signing in.

### Does it change anything on t-mobile.com, or only read data?

It makes changes on t-mobile.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/t-mobile.com/add_to_cart
