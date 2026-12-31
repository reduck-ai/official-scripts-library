# Get a Bocage product

Automatically get a Bocage product on bocage.fr. Read one product page of bocage.fr (Bocage shoes, bags and accessories, France) from its URL, as search-products and list_deals return it. Returns its id, reference, name, price, list_price (the struck-through price during a sale) and discount, its gallery pictures, its colours with their links, its sizes with their stock and the site's words for a size sold out online, the delivery line the page shows ("Livraisons et retours gratuits.") and the "Made in" badge. availability is the delivery line when a size can be ordered, else the site's sold-out words. Prices are in euros. The site shows no rating, review or coupon: those fields are null. A link to a product that no longer exists fails with a not_found error.

- Site: bocage.fr
- Address: `reduck/bocage.fr/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bocage.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bocage.fr/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.bocage.fr/b01c320036cu007-boots-rosa-marron-fonce.html (the url of search-products).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free, null otherwise.
- `id` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `discount` (string | null, optional)
- `reference` (string | null, optional)
- `price_text` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get a Bocage product" do?

Read one product page of bocage.fr (Bocage shoes, bags and accessories, France) from its URL, as search-products and list_deals return it. Returns its id, reference, name, price, list_price (the struck-through price during a sale) and discount, its gallery pictures, its colours with their links, its sizes with their stock and the site's words for a size sold out online, the delivery line the page shows ("Livraisons et retours gratuits.") and the "Made in" badge. availability is the delivery line when a size can be ordered, else the site's sold-out words. Prices are in euros. The site shows no rating, review or coupon: those fields are null. A link to a product that no longer exists fails with a not_found error.

### How do I automatically get a Bocage product on bocage.fr?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/get-product

### Is there a bocage.fr API to get a Bocage product?

You do not need one. "Get a Bocage product" drives the real bocage.fr pages in a browser, so it works whether or not bocage.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, sizes, badges, colors, coupon, images, rating, currency, delivery, discount, ships_to, condition, reference, list_price, price_text, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to bocage.fr?

No. It only uses pages of bocage.fr that are reachable without signing in.

### Does it change anything on bocage.fr, or only read data?

It only reads. It looks things up on bocage.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bocage.fr/get-product
