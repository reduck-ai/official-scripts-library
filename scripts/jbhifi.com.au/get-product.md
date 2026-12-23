# Get JB Hi-Fi product

Automatically get JB Hi-Fi product on jbhifi.com.au. Read one product page of JB Hi-Fi Australia (jbhifi.com.au) from its link or its handle: SKU, name, brand, model, price in AUD, the struck-through ticket price and the saving when the page shows a reduced price, when that price ends, the pictures of its gallery, rating and review count, JB Hi-Fi's stock statement, whether it can be bought online, the order limit, the description and whether a Marketplace seller sells it. The page shows delivery only for a postcode, so delivery and availability are null. A link to a product that no longer exists fails with a not-found error.

- Site: jbhifi.com.au
- Address: `reduck/jbhifi.com.au/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbhifi.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/get-product
```

## Input

- `url` (string, optional): The product's link on jbhifi.com.au (https://www.jbhifi.com.au/products/<handle>), as Search JB Hi-Fi products returns it.
- `handle` (string, optional): The last part of the product's link (apple-airpods-pro-3), instead of url.
- `zipCode` (string, optional): An Australian postcode (3000), set as the page's postcode picker does, with the first suburb it suggests for it. Without it, the page names no delivery place.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in AUD.
- `images` (array, optional): The pictures of the gallery, main one first.
- `rating` (number | null, optional): Average stars out of 5, as the page shows it (one decimal). Null when nobody rated it.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): Null: the page shows delivery only for a postcode.
- `ships_to` (string | null, optional): The place the page names for its delivery once a postcode is set ("Sydney, NSW 2000"). Null without a postcode: the page then names none.
- `condition` (string | null, optional): Null for a new product. The condition the site states for another ("Used", "Refurbished").
- `list_price` (number | null, optional): The struck-through ticket price shown above a reduced price. Null when the page shows none.
- `description` (string | null, optional): The product's description, as plain text.
- `marketplace` (boolean, optional): True when a JB Hi-Fi Marketplace seller sells it.
- `save_amount` (number | null, optional): The amount off the page shows ("$200 OFF"). Null when it shows none.
- `availability` (string | null, optional): Null: the page shows stock and delivery only once a postcode is entered.
- `deal_ends_at` (string | null, optional): When the reduced price ends, ISO 8601. Null when the page shows no reduced price or the site gives no end.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): JB Hi-Fi's stock statement in the page's data ("In stock").
- `can_buy_online` (boolean | null, optional)
- `shipping_price` (number | null, optional): Null: the page shows a delivery price only for a postcode.
- `limit_per_order` (integer | null, optional)

## FAQ

### What does "Get JB Hi-Fi product" do?

Read one product page of JB Hi-Fi Australia (jbhifi.com.au) from its link or its handle: SKU, name, brand, model, price in AUD, the struck-through ticket price and the saving when the page shows a reduced price, when that price ends, the pictures of its gallery, rating and review count, JB Hi-Fi's stock statement, whether it can be bought online, the order limit, the description and whether a Marketplace seller sells it. The page shows delivery only for a postcode, so delivery and availability are null. A link to a product that no longer exists fails with a not-found error.

### How do I automatically get JB Hi-Fi product on jbhifi.com.au?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/get-product

### Is there a jbhifi.com.au API to get JB Hi-Fi product?

You do not need one. "Get JB Hi-Fi product" drives the real jbhifi.com.au pages in a browser, so it works whether or not jbhifi.com.au offers an API for this.

### What information do I need to provide?

Optional: url, handle, zipCode.

### What does it return?

It returns id, url, name, brand, model, price, images, rating, currency, delivery, ships_to, condition, list_price, description, marketplace, save_amount, availability, deal_ends_at, review_count, stock_status, can_buy_online, shipping_price, limit_per_order.

### Do I need to be logged in to jbhifi.com.au?

No. It only uses pages of jbhifi.com.au that are reachable without signing in.

### Does it change anything on jbhifi.com.au, or only read data?

It only reads. It looks things up on jbhifi.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbhifi.com.au/get-product
