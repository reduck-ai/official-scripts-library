# Add Verizon device to cart

Automatically add Verizon device to cart on verizon.com. Put one Verizon device (phone, tablet, watch) in the guest cart of a signed-out visitor, as a new customer's new line, from its product page URL: optionally a variant by sku_id (as get-product lists them, else the page's default variant) and how to pay (a monthly term the page offers, or pay in full; else the page's default). Trade-in stays "Not now" and the payment path "device only", as the page has them. Returns the cart line added (line id, sku, model number, name, color, capacity, term, monthly or full price, retail price) and the cart's item count, lines, due today and due monthly in US dollars. Each call adds one more line. A variant or term the page does not offer is refused with the ones it offers. Verizon blocks product pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: verizon.com
- Address: `reduck/verizon.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/add_to_cart
```

## Input

- `url` (string, required): The device page, e.g. https://www.verizon.com/smartphones/apple-iphone-17/ (the url that search-products, list_deals and get-product return), or its path.
- `months` (integer, optional): Pay monthly over this many months, one of the terms the page offers (e.g. 12, 24, 36, 48). Left out, the page's default term.
- `sku_id` (string, optional): The variant to add (color and capacity), e.g. sku6052170, as get-product lists in variants. Left out, the page's default variant.
- `pay_in_full` (boolean, optional): Pay the full retail price today instead of monthly.

## Output

- `url` (string, required): The product page the device was added from.
- `line` (object | null, required): The cart line the add created.
- `sku_id` (string, required): The variant asked for, or the page's default.
- `currency` (string, optional): USD.
- `zip_code` (string | null, optional): The ZIP code the cart prices for.
- `due_today` (number | null, optional): What the cart says is due today.
- `cart_count` (integer | null, optional): Devices and accessories in the cart after the add.
- `due_monthly` (number | null, optional): What the cart says is due each month.
- `lines_with_devices` (integer | null, optional): Lines in the cart that have a device.

## FAQ

### What does "Add Verizon device to cart" do?

Put one Verizon device (phone, tablet, watch) in the guest cart of a signed-out visitor, as a new customer's new line, from its product page URL: optionally a variant by sku_id (as get-product lists them, else the page's default variant) and how to pay (a monthly term the page offers, or pay in full; else the page's default). Trade-in stays "Not now" and the payment path "device only", as the page has them. Returns the cart line added (line id, sku, model number, name, color, capacity, term, monthly or full price, retail price) and the cart's item count, lines, due today and due monthly in US dollars. Each call adds one more line. A variant or term the page does not offer is refused with the ones it offers. Verizon blocks product pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically add Verizon device to cart on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/add_to_cart

### Is there a verizon.com API to add Verizon device to cart?

You do not need one. "Add Verizon device to cart" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: months, sku_id, pay_in_full.

### What does it return?

It returns url, line, sku_id, currency, zip_code, due_today, cart_count, due_monthly, lines_with_devices.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It makes changes on verizon.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/add_to_cart
