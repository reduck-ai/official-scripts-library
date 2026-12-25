# Get Bambu Lab store product

Automatically get Bambu Lab store product on bambulab.com. Read one product of the Bambu Lab US store (us.store.bambulab.com) from its URL or its id (the code in its URL, as Search Bambu Lab store products gives it), optionally for one variant by its sku. Returns its name, the selected variant (the page's default, or the sku asked for) with its price in US dollars, its struck-through price, discount and promotion (for example a flash sale), whether it is in stock, its gallery pictures, every variant (colour, type, size) with its sku, name, price and stock, its average rating and review count (null when nobody reviewed it) and the first reviews the page shows. For filaments the page also advertises a lower per-roll price for 10 or more rolls: price is the price of one. The product page names no delivery place or date: delivery, shipping_price and ships_to are null. A product that does not exist fails with a not_found error.

- Site: bambulab.com
- Address: `reduck/bambulab.com/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bambulab.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bambulab.com/get-product
```

## Input

- `id` (string, optional): The product's code in its URL, for example pla-basic-filament, as Search Bambu Lab store products returns it. Used when url is not given.
- `sku` (string, optional): A variant's sku, from variants of an earlier call. Omit for the page's default variant.
- `url` (string, optional): The product's URL, https://us.store.bambulab.com/products/<id>, with or without ?id=<sku>.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page's ship-date line, for example "ETD: Ship around January 14, 2027". Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price for one item.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional)
- `promotion` (string | null, optional): The store's kind of promotion on the variant, for example flashSale.
- `list_price` (number | null, optional): The struck-through price the page shows, null when none.
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `variant_name` (string | null, optional)
- `discount_label` (string | null, optional): For example "40% OFF".
- `list_price_label` (string | null, optional): The label of the struck-through price, for example "Typical Price".
- `promotion_ends_at` (string | null, optional)

## FAQ

### What does "Get Bambu Lab store product" do?

Read one product of the Bambu Lab US store (us.store.bambulab.com) from its URL or its id (the code in its URL, as Search Bambu Lab store products gives it), optionally for one variant by its sku. Returns its name, the selected variant (the page's default, or the sku asked for) with its price in US dollars, its struck-through price, discount and promotion (for example a flash sale), whether it is in stock, its gallery pictures, every variant (colour, type, size) with its sku, name, price and stock, its average rating and review count (null when nobody reviewed it) and the first reviews the page shows. For filaments the page also advertises a lower per-roll price for 10 or more rolls: price is the price of one. The product page names no delivery place or date: delivery, shipping_price and ships_to are null. A product that does not exist fails with a not_found error.

### How do I automatically get Bambu Lab store product on bambulab.com?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/get-product

### Is there a bambulab.com API to get Bambu Lab store product?

You do not need one. "Get Bambu Lab store product" drives the real bambulab.com pages in a browser, so it works whether or not bambulab.com offers an API for this.

### What information do I need to provide?

Optional: id, sku, url.

### What does it return?

It returns id, sku, url, name, brand, price, images, rating, reviews, currency, delivery, in_stock, ships_to, variants, condition, promotion, list_price, product_id, description, availability, review_count, variant_name, discount_label, shipping_price, list_price_label, promotion_ends_at.

### Do I need to be logged in to bambulab.com?

No. It only uses pages of bambulab.com that are reachable without signing in.

### Does it change anything on bambulab.com, or only read data?

It only reads. It looks things up on bambulab.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bambulab.com/get-product
