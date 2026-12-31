# Get Bureau Vallée product

Automatically get Bureau Vallée product on bureau-vallee.fr. Fetch one Bureau Vallée France (bureau-vallee.fr) product page from its link, as Search Bureau Vallée products returns it: reference, name, brand, price in euros with taxes, struck-through price, recommended price, notes under the price (pack size, eco-participation), the promotion to claim or the volume prices (coupon, and quantity_prices with each step), badges, stock line, home delivery line, pickup line, every picture of the gallery, category path, highlights, description, characteristics, options with the one selected, rating with its breakdown, review count and the first reviews the page shows. Pass a French postcode as zipCode to get the price, stock, delivery and pickup of the Bureau Vallée store nearest to it, named in ships_to; without it, those of the web store. The page gives no delivery price: it says delivery is free from a basket amount. A link that leads to no product fails with the cause not_found, and a postcode the site does not know with an error that says so. Texts are in French.

- Site: bureau-vallee.fr
- Address: `reduck/bureau-vallee.fr/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bureau-vallee.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/get-product
```

## Input

- `url` (string, required): Link of a product page of bureau-vallee.fr, as Search Bureau Vallée products gives it.
- `zipCode` (string, optional): A French postcode, for example 69003: price, stock, delivery and pickup are those of the store nearest to it. Without it, those of the web store.

## Output

- `id` (string | null, required): The product's reference on the site.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay in euros, taxes included.
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: the volume prices (Prix dégressif : par 300 3,40 € - 6%), a product to buy with it, a refund to claim. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line. Null when the page shows none.
- `ships_to` (string | null, required): The store the page names, nearest to zipCode: price, stock and delivery are for it. Null without a postcode.
- `condition` (string | null, required): The condition among the characteristics. Null when the page states none.
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none.
- `availability` (string | null, required): The stock line, else the first delivery or pickup line that the shopper can get, in the page's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives no delivery price, only that delivery is free from a basket amount.
- `brand` (string | null, optional)
- `stock` (string | null, optional): The stock line, for example En stock : 22 disponible(s). Null when the page shows none.
- `badges` (array, optional)
- `pickup` (string | null, optional): The pickup line of the store in ships_to. Null without a postcode.
- `options` (array, optional)
- `reviews` (array, optional): The reviews the page shows first.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `description` (string | null, optional)
- `price_notes` (array, optional): The lines under the price, for example Prix du lot / 5 unités, or the eco-participation included in it.
- `quantity_prices` (array, optional): The page's table of volume prices. Empty when it has none.
- `rating_breakdown` (object | null, optional): Share of the reviews for each number of stars.
- `recommended_price` (number | null, optional): The price the page gives as Prix recommandé, not struck through, on a promotion. Null when it gives none.

## FAQ

### What does "Get Bureau Vallée product" do?

Fetch one Bureau Vallée France (bureau-vallee.fr) product page from its link, as Search Bureau Vallée products returns it: reference, name, brand, price in euros with taxes, struck-through price, recommended price, notes under the price (pack size, eco-participation), the promotion to claim or the volume prices (coupon, and quantity_prices with each step), badges, stock line, home delivery line, pickup line, every picture of the gallery, category path, highlights, description, characteristics, options with the one selected, rating with its breakdown, review count and the first reviews the page shows. Pass a French postcode as zipCode to get the price, stock, delivery and pickup of the Bureau Vallée store nearest to it, named in ships_to; without it, those of the web store. The page gives no delivery price: it says delivery is free from a basket amount. A link that leads to no product fails with the cause not_found, and a postcode the site does not know with an error that says so. Texts are in French.

### How do I automatically get Bureau Vallée product on bureau-vallee.fr?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/get-product

### Is there a bureau-vallee.fr API to get Bureau Vallée product?

You do not need one. "Get Bureau Vallée product" drives the real bureau-vallee.fr pages in a browser, so it works whether or not bureau-vallee.fr offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, stock, badges, coupon, images, pickup, rating, options, reviews, currency, delivery, ships_to, condition, attributes, breadcrumb, highlights, list_price, description, price_notes, availability, review_count, shipping_price, quantity_prices, rating_breakdown, recommended_price.

### Do I need to be logged in to bureau-vallee.fr?

No. It only uses pages of bureau-vallee.fr that are reachable without signing in.

### Does it change anything on bureau-vallee.fr, or only read data?

It only reads. It looks things up on bureau-vallee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bureau-vallee.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bureau-vallee.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bureau-vallee.fr/get-product
