# Get Clas Ohlson product

Automatically get Clas Ohlson product on clasohlson.com. Read one product of the Swedish Clas Ohlson store (clasohlson.com/se) from its URL or its article number (for example 31-2193): name, brand, category path, description, pictures, price in SEK, the struck-through price before a discount and the discount badge, the online stock line as the page writes it (for example "I lager (63)") with its quantity, and the star rating and review count the page shows. A product that does not exist fails with an error.

- Site: clasohlson.com
- Address: `reduck/clasohlson.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clasohlson.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product
```

## Input

- `id` (string, optional): The article number, e.g. 31-2193. Give url or id.
- `url` (string, optional): The product's URL on clasohlson.com/se, as Search Clas Ohlson products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The average the page shows, out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the product page shows no delivery line.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The online stock line, as the page writes it, e.g. I lager (63).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `brand` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price of the page. Null when it shows none.
- `description` (string | null, optional)
- `discount_label` (string | null, optional): The badge on the picture, e.g. -44%.
- `stock_quantity` (integer | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Clas Ohlson product" do?

Read one product of the Swedish Clas Ohlson store (clasohlson.com/se) from its URL or its article number (for example 31-2193): name, brand, category path, description, pictures, price in SEK, the struck-through price before a discount and the discount badge, the online stock line as the page writes it (for example "I lager (63)") with its quantity, and the star rating and review count the page shows. A product that does not exist fails with an error.

### How do I automatically get Clas Ohlson product on clasohlson.com?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product

### Is there a clasohlson.com API to get Clas Ohlson product?

You do not need one. "Get Clas Ohlson product" drives the real clasohlson.com pages in a browser, so it works whether or not clasohlson.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, rating, currency, delivery, condition, categories, list_price, description, availability, review_count, discount_label, shipping_price, stock_quantity, list_price_text.

### Do I need to be logged in to clasohlson.com?

No. It only uses pages of clasohlson.com that are reachable without signing in.

### Does it change anything on clasohlson.com, or only read data?

It only reads. It looks things up on clasohlson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clasohlson.com/get-product
