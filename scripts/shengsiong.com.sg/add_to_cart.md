# Add a Sheng Siong product to the cart

Automatically add a Sheng Siong product to the cart on shengsiong.com.sg. Puts a quantity of one product of Sheng Siong online (shengsiong.com.sg) in the guest cart of the browser, by the units the product page sells (not the carton option). Before the first item, the site asks a guest for a delivery postal code in Singapore: give postal_code. Returns the quantity now in the cart and every line of the cart.

- Site: shengsiong.com.sg
- Address: `reduck/shengsiong.com.sg/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shengsiong.com.sg/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/add_to_cart
```

## Input

- `url` (string, required): The product page, e.g. https://shengsiong.com.sg/product/le-bao-pork-luncheon-meat-397-g (the url of search-products, list_deals and get-product).
- `quantity` (integer, required): The number of units to add. The site refuses more than the daily purchase limit of the product (daily_purchase_limit of get-product), counting the units already in the cart.
- `postal_code` (string, optional): A Singapore postal code for the delivery, e.g. "018956". The site asks for it before the first item of a guest cart; the script uses the first address the site finds for it.

## Output

- `url` (string, optional)
- `cart` (array, optional): Every line of the cart after the addition, in the order of the site.
- `price` (number | null, optional): The price of one unit.
- `title` (string, optional)
- `currency` (string, optional): ISO 4217 code.
- `product_id` (string, optional)
- `quantity_added` (integer, optional)
- `quantity_in_cart` (integer, optional): The units of this product in the cart after the addition, with those that were in it before.

## FAQ

### What does "Add a Sheng Siong product to the cart" do?

Puts a quantity of one product of Sheng Siong online (shengsiong.com.sg) in the guest cart of the browser, by the units the product page sells (not the carton option). Before the first item, the site asks a guest for a delivery postal code in Singapore: give postal_code. Returns the quantity now in the cart and every line of the cart.

### How do I automatically add a Sheng Siong product to the cart on shengsiong.com.sg?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/add_to_cart

### Is there a shengsiong.com.sg API to add a Sheng Siong product to the cart?

You do not need one. "Add a Sheng Siong product to the cart" drives the real shengsiong.com.sg pages in a browser, so it works whether or not shengsiong.com.sg offers an API for this.

### What information do I need to provide?

Required: url, quantity. Optional: postal_code.

### What does it return?

It returns url, cart, price, title, currency, product_id, quantity_added, quantity_in_cart.

### Do I need to be logged in to shengsiong.com.sg?

No. It only uses pages of shengsiong.com.sg that are reachable without signing in.

### Does it change anything on shengsiong.com.sg, or only read data?

It makes changes on shengsiong.com.sg, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shengsiong.com.sg/add_to_cart
