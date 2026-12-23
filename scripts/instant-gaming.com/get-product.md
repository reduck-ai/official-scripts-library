# Get Instant Gaming product

Automatically get Instant Gaming product on instant-gaming.com. Read one product of Instant Gaming's German store (a game key, DLC or gift card) from its URL or its id: name, price in euros, the struck-through regular price and discount badge, stock line, delivery line, platform, edition, pictures (cover and screenshots), the site's rating out of 10 and its review count, and the details table (developer, publisher, release, genre, age rating). The returned id and URL are those of the page the site opened. An id that matches no product fails with a not_found error.

- Site: instant-gaming.com
- Address: `reduck/instant-gaming.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instant-gaming.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product
```

## Input

- `id` (string, optional): The product's number, as search-products returns it. Used when url is not given.
- `url` (string, optional): A product link of instant-gaming.com, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `details` (object, optional)
- `edition` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `platform` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `rating_max` (number, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Instant Gaming product" do?

Read one product of Instant Gaming's German store (a game key, DLC or gift card) from its URL or its id: name, price in euros, the struck-through regular price and discount badge, stock line, delivery line, platform, edition, pictures (cover and screenshots), the site's rating out of 10 and its review count, and the details table (developer, publisher, release, genre, age rating). The returned id and URL are those of the page the site opened. An id that matches no product fails with a not_found error.

### How do I automatically get Instant Gaming product on instant-gaming.com?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product

### Is there a instant-gaming.com API to get Instant Gaming product?

You do not need one. "Get Instant Gaming product" drives the real instant-gaming.com pages in a browser, so it works whether or not instant-gaming.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, images, rating, details, edition, currency, delivery, discount, in_stock, platform, condition, list_price, price_text, rating_max, description, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to instant-gaming.com?

No. It only uses pages of instant-gaming.com that are reachable without signing in.

### Does it change anything on instant-gaming.com, or only read data?

It only reads. It looks things up on instant-gaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instant-gaming.com/get-product
