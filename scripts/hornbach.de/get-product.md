# Get HORNBACH Germany product

Automatically get HORNBACH Germany product on hornbach.de. Read one product of hornbach.de from its URL or its article number: name, brand, price in euros with its sales unit and the price per base unit (per litre, per m²), price before a discount when the page shows one, pictures, rating and review count, the reviews the page shows, the home delivery line and its cost, the pickup line and stock of the shopper's store, seller, badges, variants (size, colour) with their links, specifications, description, breadcrumb and data sheets. zipCode, a German postcode, reads the page for the HORNBACH store nearest to it; without it, the site picks the store. ships_to names that store. An unknown article number, or a postcode that does not exist, fails with a not_found error.

- Site: hornbach.de
- Address: `reduck/hornbach.de/get-product`
- Updated: 2026-12-23 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hornbach.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hornbach.de/get-product
```

## Input

- `id` (string, optional): The article number (Art.-Nr.), e.g. 10328563. Used when url is not given.
- `url` (string, optional): The product page, https://www.hornbach.de/p/<name>/<article number>/, as search-products returns it.
- `zipCode` (string, optional): A German postcode, e.g. 80331: the page is read for the HORNBACH store nearest to it, named in ships_to. Without it, the site picks the store.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on, in the form get-product takes.
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery cost line and its time line, as the page writes them.
- `ships_to` (string | null, required): The HORNBACH store that the page is for, as its header names it ("München-Fröttmaning"): the price, stock and pickup are those of this store. The site names no other place.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The delivery line of home delivery when it can be ordered online, else the stock line of pickup in the store, in the page's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery adds to price, read from the page's delivery cost line ("Versand kostenlos" is 0). Null when the page shows none.
- `eans` (array, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (object | null, optional)
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array | null, optional): The reviews the page shows. Null when the reviews did not load in this run.
- `attributes` (object, optional)
- `base_price` (number | null, optional): The price per base unit that the page shows beside the price (3.16 for "3,16 €/l").
- `breadcrumb` (array, optional)
- `datasheets` (array, optional)
- `list_price` (number | null, optional)
- `price_unit` (string | null, optional): The sales unit the price is for, as the page writes it ("ST", "m²").
- `description` (string | null, optional)
- `online_order` (object | null, optional)
- `requested_id` (string | null, optional)
- `base_price_unit` (string | null, optional)

## FAQ

### What does "Get HORNBACH Germany product" do?

Read one product of hornbach.de from its URL or its article number: name, brand, price in euros with its sales unit and the price per base unit (per litre, per m²), price before a discount when the page shows one, pictures, rating and review count, the reviews the page shows, the home delivery line and its cost, the pickup line and stock of the shopper's store, seller, badges, variants (size, colour) with their links, specifications, description, breadcrumb and data sheets. zipCode, a German postcode, reads the page for the HORNBACH store nearest to it; without it, the site picks the store. ships_to names that store. An unknown article number, or a postcode that does not exist, fails with a not_found error.

### How do I automatically get HORNBACH Germany product on hornbach.de?

Ask an AI agent connected to Reduck to run reduck/hornbach.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.de/get-product

### Is there a hornbach.de API to get HORNBACH Germany product?

You do not need one. "Get HORNBACH Germany product" drives the real hornbach.de pages in a browser, so it works whether or not hornbach.de offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, eans, name, brand, price, badges, images, pickup, rating, seller, options, reviews, currency, delivery, ships_to, condition, attributes, base_price, breadcrumb, datasheets, list_price, price_unit, description, availability, online_order, requested_id, review_count, shipping_price, base_price_unit.

### Do I need to be logged in to hornbach.de?

No. It only uses pages of hornbach.de that are reachable without signing in.

### Does it change anything on hornbach.de, or only read data?

It only reads. It looks things up on hornbach.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hornbach.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hornbach.de/get-product
