# Get a brack.ch product

Automatically get a brack.ch product on brack.ch. Read one product of the Swiss shop brack.ch from its link or its article number: name, brand, subtitle, price in CHF and price before a discount, pictures, the stock line and count, the delivery date and the shipping line as the page writes them, rating and review count, variants (colour, size...) with their links, key points, manufacturer number, EAN, warranty and breadcrumbs. A link that leads to another product is refused and names it. When brack.ch refuses the browser, the run fails with cause "blocked": run it on another browser.

- Site: brack.ch
- Address: `reduck/brack.ch/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brack.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product
```

## Input

- `id` (string, optional): The brack.ch article number (Artikel-Nr.), when no url is given.
- `url` (string, optional): The product's link on brack.ch, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `intro` (string | null, optional)
- `stock` (integer | null, optional)
- `labels` (array, optional)
- `restock` (string | null, optional)
- `shipping` (string | null, optional)
- `subtitle` (string | null, optional)
- `variants` (array, optional)
- `key_points` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `warranty_months` (integer | null, optional)
- `manufacturer_number` (string | null, optional)

## FAQ

### What does "Get a brack.ch product" do?

Read one product of the Swiss shop brack.ch from its link or its article number: name, brand, subtitle, price in CHF and price before a discount, pictures, the stock line and count, the delivery date and the shipping line as the page writes them, rating and review count, variants (colour, size...) with their links, key points, manufacturer number, EAN, warranty and breadcrumbs. A link that leads to another product is refused and names it. When brack.ch refuses the browser, the run fails with cause "blocked": run it on another browser.

### How do I automatically get a brack.ch product on brack.ch?

Ask an AI agent connected to Reduck to run reduck/brack.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product

### Is there a brack.ch API to get a brack.ch product?

You do not need one. "Get a brack.ch product" drives the real brack.ch pages in a browser, so it works whether or not brack.ch offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, intro, price, stock, images, labels, rating, restock, currency, delivery, shipping, subtitle, variants, condition, key_points, list_price, breadcrumbs, availability, review_count, shipping_price, warranty_months, manufacturer_number.

### Do I need to be logged in to brack.ch?

No. It only uses pages of brack.ch that are reachable without signing in.

### Does it change anything on brack.ch, or only read data?

It only reads. It looks things up on brack.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brack.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brack.ch/get-product
