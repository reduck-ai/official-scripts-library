# Add a phone to the Cricket Wireless cart

Automatically add a phone to the Cricket Wireless cart on cricketwireless.com. Add a phone or device to the Cricket Wireless guest cart, from its product page URL (the capacity and color of that URL; get-product lists the URL of each option). Cricket adds each phone as a new line of a new-customer order, with the offer and the plan the page selects by default (a number brought to Cricket). Returns the new cart line (line id, SKU, name, color, capacity, device price, plan when the offer sets one), the order id, the number of lines in the cart and its subtotal and total. A product out of stock online, or a URL with no product, is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Cricket refuses a guest cart to other browsers. The guest cart lives in the browser that ran the script.

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/add_to_cart
```

## Input

- `url` (string, required): The product page of the phone in the capacity and color to add, for example https://www.cricketwireless.com/shop/smartphones/motorola-moto-g-2026-slipstream.

## Output

- `sku` (string, required)
- `url` (string, required)
- `line` (object, required): The line the add created.
- `order_id` (string, required): Cricket's id of the guest order that holds the cart.
- `cart_count` (integer, required)
- `total` (number | null, optional): In USD, before taxes.
- `currency` (string, optional)
- `subtotal` (number | null, optional): In USD.

## FAQ

### What does "Add a phone to the Cricket Wireless cart" do?

Add a phone or device to the Cricket Wireless guest cart, from its product page URL (the capacity and color of that URL; get-product lists the URL of each option). Cricket adds each phone as a new line of a new-customer order, with the offer and the plan the page selects by default (a number brought to Cricket). Returns the new cart line (line id, SKU, name, color, capacity, device price, plan when the offer sets one), the order id, the number of lines in the cart and its subtotal and total. A product out of stock online, or a URL with no product, is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): Cricket refuses a guest cart to other browsers. The guest cart lives in the browser that ran the script.

### How do I automatically add a phone to the Cricket Wireless cart on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/add_to_cart

### Is there a cricketwireless.com API to add a phone to the Cricket Wireless cart?

You do not need one. "Add a phone to the Cricket Wireless cart" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, line, total, currency, order_id, subtotal, cart_count.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It makes changes on cricketwireless.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/add_to_cart
