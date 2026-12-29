# Get an Answear.com product

Automatically get an Answear.com product on answear.com. Read one product of Answear.com (Poland, prices in PLN) from its URL or its id: name, brand, price, regular price and lowest price of the last 30 days when it is reduced, the extra discount given in the basket with its condition (coupon), the loyalty club's offer, badges, colour and the other colours, each size with its stock, pictures, description, its rating and review count when it has one, delivery line and delivery time. A product that is no longer sold comes back with available false. A link that leads to another product is refused.

- Site: answear.com
- Address: `reduck/answear.com/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/answear.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/answear.com/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products gives it. Give url or id.
- `url` (string, optional): The product's URL on answear.com, as search-products gives it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `available` (boolean, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `title` (string | null, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): What the basket takes off the price, with its condition, as the page says it.
- `rating` (number | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `materials` (string | null, optional)
- `club_offer` (string | null, optional): What a member of the shop's loyalty club can save on the product, as the page says it.
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `producer_code` (string | null, optional)
- `promotion_note` (string | null, optional)
- `shipping_price` (number | null, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get an Answear.com product" do?

Read one product of Answear.com (Poland, prices in PLN) from its URL or its id: name, brand, price, regular price and lowest price of the last 30 days when it is reduced, the extra discount given in the basket with its condition (coupon), the loyalty club's offer, badges, colour and the other colours, each size with its stock, pictures, description, its rating and review count when it has one, delivery line and delivery time. A product that is no longer sold comes back with available false. A link that leads to another product is refused.

### How do I automatically get an Answear.com product on answear.com?

Ask an AI agent connected to Reduck to run reduck/answear.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/get-product

### Is there a answear.com API to get an Answear.com product?

You do not need one. "Get an Answear.com product" drives the real answear.com pages in a browser, so it works whether or not answear.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, title, badges, colors, coupon, images, rating, currency, delivery, ships_to, available, condition, materials, club_offer, list_price, breadcrumbs, description, availability, review_count, producer_code, promotion_note, shipping_price, lowest_price_30_days.

### Do I need to be logged in to answear.com?

No. It only uses pages of answear.com that are reachable without signing in.

### Does it change anything on answear.com, or only read data?

It only reads. It looks things up on answear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/answear.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/answear.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/answear.com/get-product
