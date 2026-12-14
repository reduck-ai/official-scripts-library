# Get Reliance Digital product

Automatically get Reliance Digital product on reliancedigital.in. Get a Reliance Digital product with price in rupees, discount, rating and highlights.

- Site: reliancedigital.in
- Address: `reduck/reliancedigital.in/get-product`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Give it the product's slug or link. You also get the brand, model, sizes, images, categories, country of origin, seller and whether you can buy it. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reliancedigital.in/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/get-product
```

## Input

- `product` (string, required): The product's slug (from Search Reliance Digital products) or a reliancedigital.in product link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `slug` (string, required)
- `can_buy` (boolean, required)
- `item_id` (integer, required)
- `currency` (string, required): The currency of price, as a code: INR.
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `discount` (string | null, optional)
- `image_url` (string | null, optional)
- `item_code` (string | null, optional)
- `categories` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional)
- `country_of_origin` (string | null, optional)

## FAQ

### What does "Get Reliance Digital product" do?

Get one product of Reliance Digital (reliancedigital.in, India) by its slug or product link: item id, name, link, brand, model, price and struck-through price in rupees, discount, rating, whether it can be bought, its sizes, highlights, images, categories, country of origin and seller. An unknown product fails with an error that says so.

### How do I automatically get Reliance Digital product on reliancedigital.in?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/get-product

### Is there a reliancedigital.in API to get Reliance Digital product?

You do not need one. "Get Reliance Digital product" drives the real reliancedigital.in pages in a browser, so it works whether or not reliancedigital.in offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, slug, brand, model, price, sizes, images, rating, seller, can_buy, item_id, currency, discount, image_url, item_code, categories, highlights, list_price, country_of_origin.

### Do I need to be logged in to reliancedigital.in?

No. It only uses pages of reliancedigital.in that are reachable without signing in.

### Does it change anything on reliancedigital.in, or only read data?

It only reads. It looks things up on reliancedigital.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reliancedigital.in/get-product
