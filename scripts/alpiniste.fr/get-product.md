# Get an alpiniste.fr product

Automatically get an alpiniste.fr product on alpiniste.fr. One product of the outdoor shop alpiniste.fr from its URL (as search-products returns it): brand, name, price, list_price (struck-through price), the lowest price of the last 30 days the page shows, currency, pictures, stock line, delivery time, shipping line, rating and review count, colors and sizes with their availability, article number and description. The price is the one the page shows for its selected color. A product the shop no longer has fails with a not_found error.

- Site: alpiniste.fr
- Address: `reduck/alpiniste.fr/get-product`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpiniste.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/get-product
```

## Input

- `url` (string, required): The product page URL, e.g. https://www.alpiniste.fr/arcteryx-beta-jacket-veste-impermeable/

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional): The sizes of the selected color, with whether each can be ordered.
- `colors` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `shipping` (string | null, optional): The shipping line beside the price, in the page's words, e.g. Livraison gratuite (FR).
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `selected_color` (string | null, optional)
- `shipping_price` (number | null, optional)
- `lowest_price_30_days` (string | null, optional): The page's line on the lowest price of the last 30 days, in its words.

## FAQ

### What does "Get an alpiniste.fr product" do?

One product of the outdoor shop alpiniste.fr from its URL (as search-products returns it): brand, name, price, list_price (struck-through price), the lowest price of the last 30 days the page shows, currency, pictures, stock line, delivery time, shipping line, rating and review count, colors and sizes with their availability, article number and description. The price is the one the page shows for its selected color. A product the shop no longer has fails with a not_found error.

### How do I automatically get an alpiniste.fr product on alpiniste.fr?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/get-product

### Is there a alpiniste.fr API to get an alpiniste.fr product?

You do not need one. "Get an alpiniste.fr product" drives the real alpiniste.fr pages in a browser, so it works whether or not alpiniste.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, sizes, colors, coupon, images, rating, currency, delivery, shipping, ships_to, condition, list_price, description, availability, review_count, selected_color, shipping_price, lowest_price_30_days.

### Do I need to be logged in to alpiniste.fr?

No. It only uses pages of alpiniste.fr that are reachable without signing in.

### Does it change anything on alpiniste.fr, or only read data?

It only reads. It looks things up on alpiniste.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpiniste.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpiniste.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpiniste.fr/get-product
