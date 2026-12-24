# Get Instant Gaming product

Automatically get Instant Gaming product on instant-gaming.com. Read one product of Instant Gaming's German store (a game key, DLC or gift card) from its URL or its id: name, price and its currency, the struck-through regular price and discount badge, stock line, delivery line, platform, edition, pictures (cover and screenshots), the site's rating out of 10 and its review count, and the details table (developer, publisher, release, genre, age rating). Pass country to set the shopper's country, which ships_to names. The site still opens a key that this country cannot use: availability then ends with the site's warning, also in notice, and region names the key's region when the page offers several. in_stock is about the key itself, whatever the country. Prices are in the currency the site shows to the browser's address: euros from Germany, dollars from the United States. The returned id and URL are those of the page the site opened. An id that matches no product fails with a not_found error.

- Site: instant-gaming.com
- Address: `reduck/instant-gaming.com/get-product`
- Updated: 2026-12-23 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instant-gaming.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product
```

## Input

- `id` (string, optional): The product's number, as search-products returns it. Used when url is not given.
- `url` (string, optional): A product link of instant-gaming.com, as search-products returns it.
- `country` (string, optional): The shopper's country, as a two-letter code (DE, NL, GB, US), set as the site's country menu does. Omit for the country the site finds from the browser's address.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `images` (array, optional)
- `notice` (string | null, optional)
- `rating` (number | null, optional)
- `region` (string | null, optional)
- `details` (object, optional)
- `edition` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `platform` (string | null, optional)
- `ships_to` (string | null, optional)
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

Read one product of Instant Gaming's German store (a game key, DLC or gift card) from its URL or its id: name, price and its currency, the struck-through regular price and discount badge, stock line, delivery line, platform, edition, pictures (cover and screenshots), the site's rating out of 10 and its review count, and the details table (developer, publisher, release, genre, age rating). Pass country to set the shopper's country, which ships_to names. The site still opens a key that this country cannot use: availability then ends with the site's warning, also in notice, and region names the key's region when the page offers several. in_stock is about the key itself, whatever the country. Prices are in the currency the site shows to the browser's address: euros from Germany, dollars from the United States. The returned id and URL are those of the page the site opened. An id that matches no product fails with a not_found error.

### How do I automatically get Instant Gaming product on instant-gaming.com?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product

### Is there a instant-gaming.com API to get Instant Gaming product?

You do not need one. "Get Instant Gaming product" drives the real instant-gaming.com pages in a browser, so it works whether or not instant-gaming.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, price, images, notice, rating, region, details, edition, currency, delivery, discount, in_stock, platform, ships_to, condition, list_price, price_text, rating_max, description, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to instant-gaming.com?

No. It only uses pages of instant-gaming.com that are reachable without signing in.

### Does it change anything on instant-gaming.com, or only read data?

It only reads. It looks things up on instant-gaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instant-gaming.com/get-product
