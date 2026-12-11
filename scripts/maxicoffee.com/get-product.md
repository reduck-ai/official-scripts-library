# Get MaxiCoffee product

Automatically get MaxiCoffee product on maxicoffee.com. Get one MaxiCoffee product with its price in euros, availability, rating, description and photos.

- Site: maxicoffee.com
- Address: `reduck/maxicoffee.com/get-product`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Give a product id or link. You also get the brand, barcode and manufacturer reference. An unknown product id fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/maxicoffee.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/get-product
```

## Input

- `product` (string, required): MaxiCoffee product id (the product_id of Search MaxiCoffee products, e.g. 2607) or a maxicoffee.com product link.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `product_id` (string, required)
- `ean` (string | null, optional)
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): schema.org availability, e.g. InStock or OutOfStock.
- `review_count` (integer | null, optional)

## FAQ

### What does "Get MaxiCoffee product" do?

Get one product of MaxiCoffee France (maxicoffee.com) by its id or product link, from the product page's own structured data: name, brand, barcode, manufacturer reference, link, price in euros and the struck-through price when shown, availability, description, rating and review count, and product photos. An unknown product id fails with an error that says so.

### How do I automatically get MaxiCoffee product on maxicoffee.com?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/get-product

### Is there a maxicoffee.com API to get MaxiCoffee product?

You do not need one. "Get MaxiCoffee product" drives the real maxicoffee.com pages in a browser, so it works whether or not maxicoffee.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, mpn, url, name, brand, price, images, rating, currency, list_price, product_id, description, availability, review_count.

### Do I need to be logged in to maxicoffee.com?

No. It only uses pages of maxicoffee.com that are reachable without signing in.

### Does it change anything on maxicoffee.com, or only read data?

It only reads. It looks things up on maxicoffee.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/maxicoffee.com/get-product
