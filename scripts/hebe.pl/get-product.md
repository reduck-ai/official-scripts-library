# Get a Hebe.pl product

Automatically get a Hebe.pl product on hebe.pl. Reads one product of the Hebe.pl drugstore (Poland) from its page URL or its id: name, brand, short description, price in PLN, regular price, 30-day lowest price, rating, review count, seller, delivery line, store pickup line, category and pictures. Throws when the product page does not exist.

- Site: hebe.pl
- Address: `reduck/hebe.pl/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hebe.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hebe.pl/get-product
```

## Input

- `id` (string, optional): The 18-digit product id (or its short form, e.g. 410264).
- `url` (string, optional): A hebe.pl product page, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `pickup` (string | null, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (null, optional)
- `condition` (null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `long_description` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get a Hebe.pl product" do?

Reads one product of the Hebe.pl drugstore (Poland) from its page URL or its id: name, brand, short description, price in PLN, regular price, 30-day lowest price, rating, review count, seller, delivery line, store pickup line, category and pictures. Throws when the product page does not exist.

### How do I automatically get a Hebe.pl product on hebe.pl?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/get-product

### Is there a hebe.pl API to get a Hebe.pl product?

You do not need one. "Get a Hebe.pl product" drives the real hebe.pl pages in a browser, so it works whether or not hebe.pl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, pickup, rating, seller, category, currency, delivery, in_stock, ships_to, condition, list_price, description, availability, review_count, shipping_price, long_description, lowest_price_30_days.

### Do I need to be logged in to hebe.pl?

No. It only uses pages of hebe.pl that are reachable without signing in.

### Does it change anything on hebe.pl, or only read data?

It only reads. It looks things up on hebe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hebe.pl/get-product
