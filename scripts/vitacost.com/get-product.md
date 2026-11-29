# Get a Vitacost product

Automatically get a Vitacost product on vitacost.com. Read one vitacost.com product from its id, Vitacost item number or product page link: price, list price, stock, rating, review count, brand, images and variants with their ids.

- Site: vitacost.com
- Address: `reduck/vitacost.com/get-product`
- Updated: 2026-11-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/vitacost.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/vitacost.com/get-product
```

## Input

- `product` (string, required): Product id (from search-products), Vitacost item number, or a vitacost.com product page link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `images` (array, required)
- `variants` (array, required)
- `availability` (string, required): Stock state of the product, for example in_stock or out_of_stock.
- `sku` (string | null, optional): Vitacost item number of the first variant.
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional): Always null: Vitacost sells every product itself.
- `currency` (string | null, optional)
- `list_price` (number | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get a Vitacost product" do?

Read one vitacost.com product from its id, Vitacost item number or product page link: price, list price, stock, rating, review count, brand, images and variants with their ids.

### How do I automatically get a Vitacost product on vitacost.com?

Ask an AI agent connected to Reduck to run reduck/vitacost.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vitacost.com/get-product

### Is there a vitacost.com API to get a Vitacost product?

You do not need one. "Get a Vitacost product" drives the real vitacost.com pages in a browser, so it works whether or not vitacost.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, sku, url, name, brand, price, images, rating, seller, currency, variants, list_price, availability, review_count.

### Do I need to be logged in to vitacost.com?

No. It only uses pages of vitacost.com that are reachable without signing in.

### Does it change anything on vitacost.com, or only read data?

It only reads. It looks things up on vitacost.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/vitacost.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vitacost.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/vitacost.com/get-product
