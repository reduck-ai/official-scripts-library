# List Verizon cart items

Automatically list Verizon cart items on verizon.com. Read the guest cart of a signed-out visitor on Verizon (the cart add_to_cart fills, in the same browser): each line with its device (line id, sku, model number, product id, name, color, capacity, monthly term, payment type, price, retail price, quantity, picture, page URL), and the cart's item count, lines with devices, due today, due monthly and ZIP code, in US dollars. An empty cart returns no items. Verizon blocks its shop pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: verizon.com
- Address: `reduck/verizon.com/list_cart_items`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): One entry per cart line that holds a device, in the cart's order.
- `currency` (string, optional): USD.
- `zip_code` (string | null, optional): The ZIP code the cart prices for.
- `due_today` (number | null, optional): What the cart says is due today.
- `cart_count` (integer | null, optional): Devices and accessories in the cart.
- `due_monthly` (number | null, optional): What the cart says is due each month.
- `lines_with_devices` (integer | null, optional): Lines that have a device.

## FAQ

### What does "List Verizon cart items" do?

Read the guest cart of a signed-out visitor on Verizon (the cart add_to_cart fills, in the same browser): each line with its device (line id, sku, model number, product id, name, color, capacity, monthly term, payment type, price, retail price, quantity, picture, page URL), and the cart's item count, lines with devices, due today, due monthly and ZIP code, in US dollars. An empty cart returns no items. Verizon blocks its shop pages on many browsers: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically list Verizon cart items on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_cart_items

### Is there a verizon.com API to list Verizon cart items?

You do not need one. "List Verizon cart items" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, currency, zip_code, due_today, cart_count, due_monthly, lines_with_devices.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It only reads. It looks things up on verizon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/list_cart_items
