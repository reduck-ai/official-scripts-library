# Get notino.be product

Automatically get notino.be product on notino.be. Read one product of Notino Belgium (notino.be, French) from its URL, as Search notino.be products returns it: a link with /p-<id>/ reads that size or shade, a link without it reads the one the page selects. Returns url, id, product_code, order_code, ean, brand, name, variant_name, size, price and currency (EUR), unit_price line, recent_min_price (the "Prix minimal" the page shows on a promotion, else null), labels (Promo, Cadeaux...), availability (the stock line, e.g. "En stock", "Le produit est momentanément en rupture de stock"), rating out of 5 and review_count, images, delivery (the first home-delivery option: carrier, date and its condition, price) and shipping_price, pickup options, every variant with its own size, price, stock and URL, the product description and characteristics. An out-of-stock product has no price and no delivery. The reviews themselves are not returned. A link to a page that is not a product is refused.

- Site: notino.be
- Address: `reduck/notino.be/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notino.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notino.be/get-product
```

## Input

- `url` (string, required): A notino.be product link, e.g. https://www.notino.be/dior/sauvage-eau-de-parfum-pour-homme/p-15676518/ (the url of a search result).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `variants` (array, required)
- `condition` (string | null, required): Null: notino.be sells new products and states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string, optional)
- `ean` (string | null, optional)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `labels` (array, optional)
- `pickup` (array, optional)
- `order_code` (string | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `product_code` (string | null, optional)
- `variant_name` (string | null, optional)
- `characteristics` (array, optional)
- `recent_min_price` (number | null, optional): The "Prix minimal" the page shows beside a promotion price; null when the page shows none.

## FAQ

### What does "Get notino.be product" do?

Read one product of Notino Belgium (notino.be, French) from its URL, as Search notino.be products returns it: a link with /p-<id>/ reads that size or shade, a link without it reads the one the page selects. Returns url, id, product_code, order_code, ean, brand, name, variant_name, size, price and currency (EUR), unit_price line, recent_min_price (the "Prix minimal" the page shows on a promotion, else null), labels (Promo, Cadeaux...), availability (the stock line, e.g. "En stock", "Le produit est momentanément en rupture de stock"), rating out of 5 and review_count, images, delivery (the first home-delivery option: carrier, date and its condition, price) and shipping_price, pickup options, every variant with its own size, price, stock and URL, the product description and characteristics. An out-of-stock product has no price and no delivery. The reviews themselves are not returned. A link to a page that is not a product is refused.

### How do I automatically get notino.be product on notino.be?

Ask an AI agent connected to Reduck to run reduck/notino.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/get-product

### Is there a notino.be API to get notino.be product?

You do not need one. "Get notino.be product" drives the real notino.be pages in a browser, so it works whether or not notino.be offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, size, brand, price, images, labels, pickup, rating, currency, delivery, variants, condition, order_code, unit_price, description, availability, product_code, review_count, variant_name, shipping_price, characteristics, recent_min_price.

### Do I need to be logged in to notino.be?

No. It only uses pages of notino.be that are reachable without signing in.

### Does it change anything on notino.be, or only read data?

It only reads. It looks things up on notino.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notino.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notino.be/get-product
