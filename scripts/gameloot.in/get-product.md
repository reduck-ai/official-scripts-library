# Get GameLoot product

Automatically get GameLoot product on gameloot.in. Read one product of GameLoot (gameloot.in) from its URL or its slug: name, id, SKU, price in INR, price before a discount when shown, sale flag, pictures, stock line, condition (New, Pre-owned), rating and review count when someone reviewed it, the free delivery line and the description. Optional: an Indian pincode, which the page checks: the result then says whether it is serviceable and the delivery time the page gives for it. A link to a product that no longer exists is refused.

- Site: gameloot.in
- Address: `reduck/gameloot.in/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gameloot.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gameloot.in/get-product
```

## Input

- `url` (string, required): The product's URL (https://gameloot.in/shop/<slug>/), as search-products returns it, or its slug alone.
- `zipCode` (string, optional): An Indian pincode (6 digits): the page checks it and gives the delivery line for it. Omit for the page's own delivery line for India.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): With zipCode, the line the pincode check draws (for example "Pincode 400001 is serviceable. Expect delivery within 3 to 4 days."); else the page's free delivery line.
- `ships_to` (string | null, required): "Pincode <zipCode>" as the pincode check names it; null without zipCode: the page's delivery line is then one promise for India.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `tags` (string | null, optional)
- `badges` (array, optional)
- `labels` (array, optional)
- `on_sale` (boolean, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `free_delivery` (string | null, optional)
- `list_price_text` (string | null, optional)
- `pincode_serviceable` (boolean | null, optional): Null without zipCode.

## FAQ

### What does "Get GameLoot product" do?

Read one product of GameLoot (gameloot.in) from its URL or its slug: name, id, SKU, price in INR, price before a discount when shown, sale flag, pictures, stock line, condition (New, Pre-owned), rating and review count when someone reviewed it, the free delivery line and the description. Optional: an Indian pincode, which the page checks: the result then says whether it is serviceable and the delivery time the page gives for it. A link to a product that no longer exists is refused.

### How do I automatically get GameLoot product on gameloot.in?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/get-product

### Is there a gameloot.in API to get GameLoot product?

You do not need one. "Get GameLoot product" drives the real gameloot.in pages in a browser, so it works whether or not gameloot.in offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, sku, url, name, tags, price, badges, images, labels, rating, on_sale, currency, delivery, ships_to, condition, list_price, price_text, description, availability, review_count, free_delivery, shipping_price, list_price_text, pincode_serviceable.

### Do I need to be logged in to gameloot.in?

No. It only uses pages of gameloot.in that are reachable without signing in.

### Does it change anything on gameloot.in, or only read data?

It only reads. It looks things up on gameloot.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gameloot.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gameloot.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gameloot.in/get-product
