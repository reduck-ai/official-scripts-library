# Get a Fressnapf.de product

Automatically get a Fressnapf.de product on fressnapf.de. Read one product of the Fressnapf Germany pet shop from its URL or its article number. Returns its name, brand, price in euros, the struck-through price and saving when reduced, the Friends members' price, unit price, pictures, stock, the delivery and Click & Collect lines as the page writes them, rating and review count, its variants (sizes, packs) with their own price and stock, the selected one, badges, multibuy promotions, selling points, description, composition and EAN. A link to a product that no longer exists fails with a not-found error. Delivery is for Germany: the page names no other place.

- Site: fressnapf.de
- Address: `reduck/fressnapf.de/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fressnapf.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/get-product
```

## Input

- `id` (string, optional): The article number, e.g. 1003112004 (the id of search-products). Used when url is not given.
- `url` (string, optional): The product page, e.g. https://www.fressnapf.de/p/royal-canin-maxi-adult-15-kg-1003112004/

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): Brand and name, as the page title writes them.
- `price` (number | null, required): The price everyone pays for the selected variant, in euros.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (null, required)
- `condition` (null, required)
- `availability` (string | null, required): The delivery line of the page, e.g. "Lieferung: In 1 - 3 Tagen".
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page only says shipping costs are extra.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional): The Click & Collect line of the page, e.g. "Click & Collect: In 2-4 Stunden in deinem Markt abholbereit".
- `savings` (number | null, optional)
- `summary` (string | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `unit_price` (string | null, optional)
- `breadcrumbs` (array, optional)
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `marketplace` (boolean | null, optional)
- `purchasable` (boolean | null, optional)
- `stock_status` (string | null, optional): The site's stock code, e.g. inStock, outOfStock.
- `friends_price` (number | null, optional): The lower price for members of the Fressnapf Friends programme, when the page shows one.
- `selling_points` (array, optional)
- `savings_percent` (string | null, optional)
- `selected_variant` (string | null, optional)
- `max_order_quantity` (integer | null, optional)

## FAQ

### What does "Get a Fressnapf.de product" do?

Read one product of the Fressnapf Germany pet shop from its URL or its article number. Returns its name, brand, price in euros, the struck-through price and saving when reduced, the Friends members' price, unit price, pictures, stock, the delivery and Click & Collect lines as the page writes them, rating and review count, its variants (sizes, packs) with their own price and stock, the selected one, badges, multibuy promotions, selling points, description, composition and EAN. A link to a product that no longer exists fails with a not-found error. Delivery is for Germany: the page names no other place.

### How do I automatically get a Fressnapf.de product on fressnapf.de?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/get-product

### Is there a fressnapf.de API to get a Fressnapf.de product?

You do not need one. "Get a Fressnapf.de product" drives the real fressnapf.de pages in a browser, so it works whether or not fressnapf.de offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, pickup, rating, savings, summary, currency, delivery, ships_to, variants, condition, list_price, promotions, unit_price, breadcrumbs, composition, description, marketplace, purchasable, availability, review_count, stock_status, friends_price, selling_points, shipping_price, savings_percent, selected_variant, max_order_quantity.

### Do I need to be logged in to fressnapf.de?

No. It only uses pages of fressnapf.de that are reachable without signing in.

### Does it change anything on fressnapf.de, or only read data?

It only reads. It looks things up on fressnapf.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fressnapf.de/get-product
