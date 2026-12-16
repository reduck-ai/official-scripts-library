# Get Sport Chek product

Automatically get Sport Chek product on sportchek.ca. Get a Sport Chek product: price in Canadian dollars, rating, features and every colour and size with its stock.

- Site: sportchek.ca
- Address: `reduck/sportchek.ca/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to check the price and stock of one product. Give the product code or link. Each variant tells if it is on sale, if it can be bought, the quantity the site can ship online and if it ships to home. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sportchek.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/get-product
```

## Input

- `product` (string, required): The product's code (e.g. 84285543F, from Search Sport Chek products) or a sportchek.ca product link.

## Output

- `code` (string, required)
- `name` (string | null, required)
- `currency` (string, required)
- `variants` (array, required)
- `url` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `features` (array, optional)
- `price_max` (number | null, optional)
- `categories` (array, optional)
- `description` (string | null, optional)
- `review_count` (number | null, optional)

## FAQ

### What does "Get Sport Chek product" do?

Get one product of Sport Chek (sportchek.ca, Canada) by its code or product link: name, link, brand, rating, review count, lowest and highest price in Canadian dollars, description, features, categories, images, and every variant (colour, size) with its sku, price, price before a sale, whether it is on sale and can be bought, the quantity the site can ship online and whether it ships to home. An unknown product fails with an error that says so.

### How do I automatically get Sport Chek product on sportchek.ca?

Ask an AI agent connected to Reduck to run reduck/sportchek.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/get-product

### Is there a sportchek.ca API to get Sport Chek product?

You do not need one. "Get Sport Chek product" drives the real sportchek.ca pages in a browser, so it works whether or not sportchek.ca offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, code, name, brand, price, images, rating, currency, features, variants, price_max, categories, description, review_count.

### Do I need to be logged in to sportchek.ca?

No. It only uses pages of sportchek.ca that are reachable without signing in.

### Does it change anything on sportchek.ca, or only read data?

It only reads. It looks things up on sportchek.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sportchek.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sportchek.ca/get-product
