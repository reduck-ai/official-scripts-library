# Get Intertoys product

Automatically get Intertoys product on intertoys.nl. Read one Intertoys.nl product page from its URL or its path: name, article number, brand, price and the advisory price before a discount, currency, pictures, rating and review count, EAN, manufacturer number, breadcrumb, description and the delivery price Intertoys states for the Netherlands. A link that leads to no product fails with a not-found error.

- Site: intertoys.nl
- Address: `reduck/intertoys.nl/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intertoys.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/get-product
```

## Input

- `url` (string, required): The product's link on intertoys.nl, as search-products returns it (https://www.intertoys.nl/lego-grote-minifiguur-van-de-kerstman-40820), or its path (lego-grote-minifiguur-van-de-kerstman-40820).

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `ean` (string | null, optional)
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `material` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_rate` (number | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Intertoys product" do?

Read one Intertoys.nl product page from its URL or its path: name, article number, brand, price and the advisory price before a discount, currency, pictures, rating and review count, EAN, manufacturer number, breadcrumb, description and the delivery price Intertoys states for the Netherlands. A link that leads to no product fails with a not-found error.

### How do I automatically get Intertoys product on intertoys.nl?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/get-product

### Is there a intertoys.nl API to get Intertoys product?

You do not need one. "Get Intertoys product" drives the real intertoys.nl pages in a browser, so it works whether or not intertoys.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, mpn, url, name, brand, color, price, badges, images, rating, currency, delivery, material, condition, breadcrumb, list_price, price_text, description, review_count, delivery_rate, shipping_price, list_price_text.

### Do I need to be logged in to intertoys.nl?

No. It only uses pages of intertoys.nl that are reachable without signing in.

### Does it change anything on intertoys.nl, or only read data?

It only reads. It looks things up on intertoys.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intertoys.nl/get-product
