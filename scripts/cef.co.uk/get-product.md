# Get a CEF product

Automatically get a CEF product on cef.co.uk. Read one product of CEF (cef.co.uk, the UK electrical wholesaler) from its URL or its id: name, brand, part code, GTIN, categories, price including VAT and price_ex_vat (the price the page shows first), bulk savings tiers, pictures, the delivery stock line, the delivery terms (free over £50, a fee under it), Trustpilot rating, review count and the reviews the page shows. CEF delivers across the UK with one promise, so ships_to is null, and shipping_price is null as its fee depends on the basket total. A product that no longer exists fails with an error.

- Site: cef.co.uk
- Address: `reduck/cef.co.uk/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cef.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/get-product
```

## Input

- `id` (string, optional): The product id, as search-products gives it (the number at the start of the URL's last part).
- `url` (string, optional): The product's URL on cef.co.uk, as search-products gives it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required): The struck "Was" price of a sale, VAT included like price.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `gtin` (string | null, optional)
- `unit` (string | null, optional)
- `badge` (string | null, optional): The badge above the price, as "PRICE DROP".
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `part_code` (string | null, optional)
- `stock_code` (string | null, optional)
- `bulk_savings` (object | null, optional)
- `price_ex_vat` (number | null, optional): The price the page shows first, VAT excluded.
- `list_price_ex_vat` (number | null, optional): The struck "Was" price as the page shows it, VAT excluded.

## FAQ

### What does "Get a CEF product" do?

Read one product of CEF (cef.co.uk, the UK electrical wholesaler) from its URL or its id: name, brand, part code, GTIN, categories, price including VAT and price_ex_vat (the price the page shows first), bulk savings tiers, pictures, the delivery stock line, the delivery terms (free over £50, a fee under it), Trustpilot rating, review count and the reviews the page shows. CEF delivers across the UK with one promise, so ships_to is null, and shipping_price is null as its fee depends on the basket total. A product that no longer exists fails with an error.

### How do I automatically get a CEF product on cef.co.uk?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/get-product

### Is there a cef.co.uk API to get a CEF product?

You do not need one. "Get a CEF product" drives the real cef.co.uk pages in a browser, so it works whether or not cef.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, unit, badge, brand, price, coupon, images, rating, reviews, currency, delivery, ships_to, condition, part_code, list_price, stock_code, availability, bulk_savings, price_ex_vat, review_count, shipping_price, list_price_ex_vat.

### Do I need to be logged in to cef.co.uk?

No. It only uses pages of cef.co.uk that are reachable without signing in.

### Does it change anything on cef.co.uk, or only read data?

It only reads. It looks things up on cef.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cef.co.uk/get-product
