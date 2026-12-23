# Get Interdiscount product

Automatically get Interdiscount product on interdiscount.ch. Read one Interdiscount (Switzerland) product page, from its URL or its product code (as search-products returns it). Returns code, name, brand, url, price in CHF, list_price (the "statt" price) and savings when reduced, promotion labels, images, availability and delivery as the page's delivery box writes them ("Heimlieferung, am Montag geliefert", "Liefertermin unbekannt"), shipping_price (0 when the page offers free delivery), rating, review_count, the reviews the page shows, breadcrumb, energy class, warranty and EAN. A code that no longer exists fails with an error.

- Site: interdiscount.ch
- Address: `reduck/interdiscount.ch/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/interdiscount.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/get-product
```

## Input

- `url` (string, optional): A product page link of interdiscount.ch, as search-products returns it.
- `code` (string, optional): The product code, for example 0014176704. Used when url is not given.

## Output

- `url` (string, required)
- `code` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `savings` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `availability` (string | null, optional)
- `energy_class` (string | null, optional)
- `review_count` (integer | null, optional)
- `specification` (string | null, optional)
- `delivery_lines` (array, optional)
- `shipping_price` (number | null, optional)
- `warranty_months` (integer | null, optional)

## FAQ

### What does "Get Interdiscount product" do?

Read one Interdiscount (Switzerland) product page, from its URL or its product code (as search-products returns it). Returns code, name, brand, url, price in CHF, list_price (the "statt" price) and savings when reduced, promotion labels, images, availability and delivery as the page's delivery box writes them ("Heimlieferung, am Montag geliefert", "Liefertermin unbekannt"), shipping_price (0 when the page offers free delivery), rating, review_count, the reviews the page shows, breadcrumb, energy class, warranty and EAN. A code that no longer exists fails with an error.

### How do I automatically get Interdiscount product on interdiscount.ch?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/get-product

### Is there a interdiscount.ch API to get Interdiscount product?

You do not need one. "Get Interdiscount product" drives the real interdiscount.ch pages in a browser, so it works whether or not interdiscount.ch offers an API for this.

### What information do I need to provide?

Optional: url, code.

### What does it return?

It returns ean, url, code, name, brand, price, images, rating, reviews, savings, currency, delivery, condition, breadcrumb, list_price, promotions, availability, energy_class, review_count, specification, delivery_lines, shipping_price, warranty_months.

### Do I need to be logged in to interdiscount.ch?

No. It only uses pages of interdiscount.ch that are reachable without signing in.

### Does it change anything on interdiscount.ch, or only read data?

It only reads. It looks things up on interdiscount.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/interdiscount.ch/get-product
