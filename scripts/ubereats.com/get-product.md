# Get Uber Eats UK store and menu

Automatically get Uber Eats UK store and menu on ubereats.com. Read one Uber Eats UK store page (a restaurant or shop) for a delivery address: its name, pictures, rating and rating count, delivery time, delivery fee, opening hours line, address, cuisines, price range, and its whole menu by section, each item with its price, description, picture, offer and whether it is sold out. Takes the store link that Search Uber Eats UK returns. Fails with cause "blocked" when Uber Eats refuses the browser.

- Site: ubereats.com
- Address: `reduck/ubereats.com/get-product`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ubereats.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ubereats.com/get-product
```

## Input

- `url` (string, required): The store's link, as Search Uber Eats UK returns it (https://www.ubereats.com/gb/store/<name>/<id>).
- `address` (string, optional): The UK delivery address or postcode the delivery time and fee are for.

## Output

- `url` (string, required)
- `menu` (array, required)
- `name` (string, required)
- `price` (null, required): Null: a store has no single price; each menu item has its own.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required): The currency of the menu prices.
- `delivery` (string | null, required)
- `condition` (null, required)
- `availability` (string | null, required): The closed message when the store is closed, else its delivery line ("14 min • £2.99").
- `review_count` (integer | null, required): "700+" is 700.
- `shipping_price` (number | null, required)
- `phone` (string | null, optional)
- `address` (string | null, optional)
- `is_open` (boolean | null, optional)
- `cuisines` (array, optional)
- `distance` (string | null, optional)
- `has_offers` (boolean | null, optional)
- `store_uuid` (string, optional)
- `price_range` (string | null, optional)
- `delivery_time` (string | null, optional)
- `opening_hours` (string | null, optional): As the page writes it ("Open until 23:59").
- `delivery_address` (string | null, optional)
- `review_count_text` (string | null, optional)

## FAQ

### What does "Get Uber Eats UK store and menu" do?

Read one Uber Eats UK store page (a restaurant or shop) for a delivery address: its name, pictures, rating and rating count, delivery time, delivery fee, opening hours line, address, cuisines, price range, and its whole menu by section, each item with its price, description, picture, offer and whether it is sold out. Takes the store link that Search Uber Eats UK returns. Fails with cause "blocked" when Uber Eats refuses the browser.

### How do I automatically get Uber Eats UK store and menu on ubereats.com?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/get-product

### Is there a ubereats.com API to get Uber Eats UK store and menu?

You do not need one. "Get Uber Eats UK store and menu" drives the real ubereats.com pages in a browser, so it works whether or not ubereats.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: address.

### What does it return?

It returns url, menu, name, phone, price, images, rating, address, is_open, cuisines, currency, delivery, distance, condition, has_offers, store_uuid, price_range, availability, review_count, delivery_time, opening_hours, shipping_price, delivery_address, review_count_text.

### Do I need to be logged in to ubereats.com?

No. It only uses pages of ubereats.com that are reachable without signing in.

### Does it change anything on ubereats.com, or only read data?

It only reads. It looks things up on ubereats.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ubereats.com/get-product
