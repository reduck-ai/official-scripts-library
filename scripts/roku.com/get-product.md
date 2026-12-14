# Get Roku product

Automatically get Roku product on roku.com. Read one product of the Roku US store from its page URL (for example https://www.roku.com/products/players/roku-streaming-stick, the url of list_deals): name, SKU, MPN, GTIN, category, description, pictures, its variants with their price and stock, the price and the price before a discount in US dollars, the deal headline when one runs, the store's availability (in stock, backorder, out of stock) and the customer rating with its review count. It reads the US store also from a browser in another country.

- Site: roku.com
- Address: `reduck/roku.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product
```

## Input

- `url` (string, required): The product page on www.roku.com, for example https://www.roku.com/products/players/roku-streaming-stick.

## Output

- `sku` (string, required): Roku's product code, for example 3840R; for a series page with several sizes, the code of the series or its first variant.
- `url` (string, required)
- `name` (string, required)
- `cta` (string | null, optional)
- `mpn` (string | null, optional)
- `deal` (string | null, optional): The headline of the running offer, as the store writes it; null when none.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the store asks now for sku, in USD.
- `images` (array, optional)
- `rating` (number | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `variants` (array, optional): The sizes or versions the page sells, each with its own price and stock.
- `deal_terms` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The store's state for sku, for example in-stock, backorder.
- `max_quantity` (integer | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get Roku product" do?

Read one product of the Roku US store from its page URL (for example https://www.roku.com/products/players/roku-streaming-stick, the url of list_deals): name, SKU, MPN, GTIN, category, description, pictures, its variants with their price and stock, the price and the price before a discount in US dollars, the deal headline when one runs, the store's availability (in stock, backorder, out of stock) and the customer rating with its review count. It reads the US store also from a browser in another country.

### How do I automatically get Roku product on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product

### Is there a roku.com API to get Roku product?

You do not need one. "Get Roku product" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns cta, mpn, sku, url, deal, gtin, name, brand, price, images, rating, category, currency, variants, deal_terms, list_price, description, availability, max_quantity, review_count.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It only reads. It looks things up on roku.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/get-product
