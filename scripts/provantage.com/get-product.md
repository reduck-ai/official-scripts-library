# Get Provantage product

Automatically get Provantage product on provantage.com. Read one Provantage product page from its SKU (the item code that list_deals and search-products return) or its URL. Returns the name, description, brand, manufacturer part number, GTIN, pictures, price and currency, availability and condition, the stock text, and the price lines of the price box as the page writes them (manufacturer list, regular, current, savings). Provantage shows no ratings or reviews. An unknown SKU is refused.

- Site: provantage.com
- Address: `reduck/provantage.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/get-product
```

## Input

- `sku` (string, optional): Provantage item code, e.g. BRTL06J (list_deals or search-products sku).
- `url` (string, optional): A provantage.com product URL (.../~7<SKU>.htm). Give sku or url.

## Output

- `sku` (string, required): Provantage item code.
- `url` (string, required): The product page read.
- `gtin` (string | null, optional): UPC / GTIN code.
- `brand` (string | null, optional): Manufacturer name.
- `price` (number | null, optional): Current price.
- `stock` (string | null, optional): Stock text of the price box, e.g. 48 IN STOCK.
- `title` (string | null, optional): Product name.
- `images` (array, optional): Product pictures.
- `currency` (string | null, optional): ISO currency code, USD.
- `condition` (string | null, optional): schema.org item condition, e.g. NewCondition.
- `image_url` (string | null, optional): Main product picture.
- `description` (string | null, optional): Product description.
- `price_lines` (array, optional): Each line of the price box with an amount, in page order, as the page writes it (e.g. Mfr List: $174.99, Regular: $116.07, Only $101.07, Save $73.92 (42%)).
- `availability` (string | null, optional): schema.org availability, e.g. InStock.
- `mfr_part_number` (string | null, optional): Manufacturer part number.

## FAQ

### What does "Get Provantage product" do?

Read one Provantage product page from its SKU (the item code that list_deals and search-products return) or its URL. Returns the name, description, brand, manufacturer part number, GTIN, pictures, price and currency, availability and condition, the stock text, and the price lines of the price box as the page writes them (manufacturer list, regular, current, savings). Provantage shows no ratings or reviews. An unknown SKU is refused.

### How do I automatically get Provantage product on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/get-product

### Is there a provantage.com API to get Provantage product?

You do not need one. "Get Provantage product" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, gtin, brand, price, stock, title, images, currency, condition, image_url, description, price_lines, availability, mfr_part_number.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It only reads. It looks things up on provantage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/get-product
