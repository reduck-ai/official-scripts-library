# Add Aaron's product to cart

Automatically add Aaron's product to cart on aarons.com. Put one Aaron's (rent-to-own) product in the cart of the browser, from its SKU or its URL, with the lease plan the product page offers: weekly (with EZPay) or monthly payments, and the plan length in months (for example 12, 18 or 24, as the product's plan tiles show them; omit it to keep the page's selected plan). It does not sign in, apply or check out. Aaron's cart holds one lease at a time: adding a product replaces the one already in the cart. Returns the product's cart line (SKU, title, brand, URL, picture) and the number of items in the cart. A product with no lease button (out of stock) fails with an error that says so, and a plan length the product does not offer fails with the lengths it offers. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

- Site: aarons.com
- Address: `reduck/aarons.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/add_to_cart
```

## Input

- `sku` (string, optional): Aaron's item id, e.g. 7301NTJ, as Search Aaron's products returns it. Give sku or url.
- `url` (string, optional): The product page on www.aarons.com, e.g. https://www.aarons.com/7301NTJ.html. Give sku or url.
- `payment` (string, optional): weekly = the page's Weekly with EZPay tab; monthly = its Monthly tab.
- `lease_term_months` (integer, optional): Length of the lease plan in months, one of the product's plan tiles (12 = 52 weeks, 18 = 78 weeks, 24 = 104 weeks). Omit to keep the plan the page selects.

## Output

- `sku` (string, required): The product added.
- `line` (object | null, required): The product's line in the cart after the add; null if the cart does not show it.
- `payment` (string, required): weekly or monthly, as sent with the add.
- `cart_count` (integer, required): Number of lines in the cart after the add.
- `lease_term_months` (integer, required): The plan length sent with the add.

## FAQ

### What does "Add Aaron's product to cart" do?

Put one Aaron's (rent-to-own) product in the cart of the browser, from its SKU or its URL, with the lease plan the product page offers: weekly (with EZPay) or monthly payments, and the plan length in months (for example 12, 18 or 24, as the product's plan tiles show them; omit it to keep the page's selected plan). It does not sign in, apply or check out. Aaron's cart holds one lease at a time: adding a product replaces the one already in the cart. Returns the product's cart line (SKU, title, brand, URL, picture) and the number of items in the cart. A product with no lease button (out of stock) fails with an error that says so, and a plan length the product does not offer fails with the lengths it offers. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

### How do I automatically add Aaron's product to cart on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/add_to_cart

### Is there a aarons.com API to add Aaron's product to cart?

You do not need one. "Add Aaron's product to cart" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, payment, lease_term_months.

### What does it return?

It returns sku, line, payment, cart_count, lease_term_months.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It makes changes on aarons.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/add_to_cart
