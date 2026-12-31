# Get a Cash Express product

Automatically get a Cash Express product on cashexpress.fr. Read one product of cashexpress.fr, the French second-hand chain, from its URL (as search-products returns it). Returns its name, brand, the price of the offer the page selects (in euros), the struck-through price when the page shows one, the condition of that offer, the Cash Express store that sells it, its option groups (condition, storage, colour...) with each value's price as the page shows it and whether it is selected or unavailable, its badges and its pictures. Each URL names one variant: another variant has its own URL. The page shows no rating, no stock line and no delivery price: those fields are null.

- Site: cashexpress.fr
- Address: `reduck/cashexpress.fr/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashexpress.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/get-product
```

## Input

- `url` (string, required): The product's URL, e.g. https://www.cashexpress.fr/p-4048/1517858/apple-iphone-13 (from search-products).

## Output

- `id` (string, required): The id of the variant the page shows.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the offer the page selects, in euros.
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): The condition (État) selected on the page, in its words.
- `list_price` (number | null, required): The struck-through price beside price, null when none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `store` (string | null, optional): The Cash Express store the offer comes from.
- `badges` (array, optional)
- `seller` (string | null, optional): The line that names who sells the offer, e.g. "Vendu par Cash Express".
- `options` (array, optional)
- `price_text` (string | null, optional)

## FAQ

### What does "Get a Cash Express product" do?

Read one product of cashexpress.fr, the French second-hand chain, from its URL (as search-products returns it). Returns its name, brand, the price of the offer the page selects (in euros), the struck-through price when the page shows one, the condition of that offer, the Cash Express store that sells it, its option groups (condition, storage, colour...) with each value's price as the page shows it and whether it is selected or unavailable, its badges and its pictures. Each URL names one variant: another variant has its own URL. The page shows no rating, no stock line and no delivery price: those fields are null.

### How do I automatically get a Cash Express product on cashexpress.fr?

Ask an AI agent connected to Reduck to run reduck/cashexpress.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/get-product

### Is there a cashexpress.fr API to get a Cash Express product?

You do not need one. "Get a Cash Express product" drives the real cashexpress.fr pages in a browser, so it works whether or not cashexpress.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, store, badges, coupon, images, rating, seller, options, currency, delivery, ships_to, condition, list_price, price_text, availability, review_count, shipping_price.

### Do I need to be logged in to cashexpress.fr?

No. It only uses pages of cashexpress.fr that are reachable without signing in.

### Does it change anything on cashexpress.fr, or only read data?

It only reads. It looks things up on cashexpress.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashexpress.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashexpress.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashexpress.fr/get-product
