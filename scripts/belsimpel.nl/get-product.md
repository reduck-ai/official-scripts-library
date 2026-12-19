# Get Belsimpel product

Automatically get Belsimpel product on belsimpel.nl. Read one product of Belsimpel.nl (Dutch phone and accessories shop) from its URL or its id (the path Search Belsimpel products returns, for example apple-iphone-16/128gb-zwart). Returns its name, price in euros (the device alone, without a subscription), pictures, online stock line and delivery line as the page writes them (for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis"), shipping price (0 when the page says delivery is free), rating on Belsimpel's scale of 10 with the review count, brand, SKU and EAN, and the outlet offer the page links to when it shows one. Fails with cause "not_found" when the page does not exist. When Belsimpel refuses this browser, the run fails with cause "blocked": run it again on another browser, from the Netherlands.

- Site: belsimpel.nl
- Address: `reduck/belsimpel.nl/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belsimpel.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product
```

## Input

- `url` (string, required): The product's URL on www.belsimpel.nl, or its id from Search Belsimpel products (for example apple-iphone-16/128gb-zwart).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition apart from the name (for example "Refurbished" in it).
- `availability` (string | null, required): The online stock line as the page writes it, for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `list_price` (number | null, optional): The price the page shows before Belsimpel's own, with its label in list_price_label (for example "adviesprijs Samsung"). Null when it shows none.
- `price_text` (string | null, optional)
- `rating_max` (number | null, optional)
- `outlet_offer` (object | null, optional)
- `list_price_label` (string | null, optional)
- `store_availability` (string | null, optional): The stock line of Belsimpel's shop, as the page writes it (for example "Winkel: Op voorraad").

## FAQ

### What does "Get Belsimpel product" do?

Read one product of Belsimpel.nl (Dutch phone and accessories shop) from its URL or its id (the path Search Belsimpel products returns, for example apple-iphone-16/128gb-zwart). Returns its name, price in euros (the device alone, without a subscription), pictures, online stock line and delivery line as the page writes them (for example "Op voorraad: Voor 23:59 uur besteld, morgen in huis"), shipping price (0 when the page says delivery is free), rating on Belsimpel's scale of 10 with the review count, brand, SKU and EAN, and the outlet offer the page links to when it shows one. Fails with cause "not_found" when the page does not exist. When Belsimpel refuses this browser, the run fails with cause "blocked": run it again on another browser, from the Netherlands.

### How do I automatically get Belsimpel product on belsimpel.nl?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product

### Is there a belsimpel.nl API to get Belsimpel product?

You do not need one. "Get Belsimpel product" drives the real belsimpel.nl pages in a browser, so it works whether or not belsimpel.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, images, rating, currency, delivery, condition, list_price, price_text, rating_max, availability, outlet_offer, review_count, shipping_price, list_price_label, store_availability.

### Do I need to be logged in to belsimpel.nl?

No. It only uses pages of belsimpel.nl that are reachable without signing in.

### Does it change anything on belsimpel.nl, or only read data?

It only reads. It looks things up on belsimpel.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belsimpel.nl/get-product
