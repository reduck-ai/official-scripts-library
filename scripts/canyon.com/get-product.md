# Get a Canyon product

Automatically get a Canyon product on canyon.com. Read one product of canyon.com's German store (de-de) from its URL or its id (4284): name, price and struck-through price with the savings line, images of the gallery, rating and review count, the frame sizes shown, each variant (size) with its own price and stock status, the badges, the description, and the delivery date line when the URL selects a size. Prices in euros.

- Site: canyon.com
- Address: `reduck/canyon.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canyon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canyon.com/get-product
```

## Input

- `id` (string, optional): Canyon's product id, e.g. 4284, used when url is not given.
- `url` (string, optional): The product page, as search-products gives it, e.g. https://www.canyon.com/de-de/rennrad/race-rennrad/ultimate/cf-sl/ultimate-cf-young-hero/4284.html. A URL with a size (dwvar_..._pv_rahmengroesse) shows that size's delivery date.
- `country` (string, optional): Only DE is served (the de-de store). Another country is refused.
- `zipCode` (string, optional): Not used: the product page names no delivery place and takes no postcode. Accepted for the shop contract.

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The same delivery date line as availability.
- `ships_to` (string | null, required): Null: the page names no place; its delivery is for Germany.
- `condition` (string | null, required): Null: the page states no condition beside its price.
- `list_price` (number | null, required): The struck-through price.
- `availability` (string | null, required): The delivery date line ("Liefertermin: ...") once a size is selected by the URL; null while the page asks to choose a size. Each size's stock is in variants.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `sizes` (array, optional)
- `badges` (array, optional)
- `savings` (string | null, optional): E.g. "Du sparst 500 € (-25%)".
- `variants` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get a Canyon product" do?

Read one product of canyon.com's German store (de-de) from its URL or its id (4284): name, price and struck-through price with the savings line, images of the gallery, rating and review count, the frame sizes shown, each variant (size) with its own price and stock status, the badges, the description, and the delivery date line when the URL selects a size. Prices in euros.

### How do I automatically get a Canyon product on canyon.com?

Ask an AI agent connected to Reduck to run reduck/canyon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/get-product

### Is there a canyon.com API to get a Canyon product?

You do not need one. "Get a Canyon product" drives the real canyon.com pages in a browser, so it works whether or not canyon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, name, price, sizes, badges, coupon, images, rating, savings, currency, delivery, ships_to, variants, condition, list_price, price_text, description, availability, review_count, shipping_price.

### Do I need to be logged in to canyon.com?

No. It only uses pages of canyon.com that are reachable without signing in.

### Does it change anything on canyon.com, or only read data?

It only reads. It looks things up on canyon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canyon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canyon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canyon.com/get-product
