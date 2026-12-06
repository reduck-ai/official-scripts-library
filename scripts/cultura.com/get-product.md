# Get Cultura product

Automatically get Cultura product on cultura.com. Get the details of one Cultura product.

- Site: cultura.com
- Address: `reduck/cultura.com/get-product`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Give it a product link or id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultura.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product
```

## Input

- `product` (string, required): A cultura.com product link (https://www.cultura.com/p-....html) or a product id from search-products.

## Output

- `id` (string, required): Cultura product id (sku), used by add_to_cart and get-product-offers.
- `url` (string, required): The product page, in the form get-product takes.
- `ean` (string | null, optional): The product's barcode.
- `name` (string | null, optional): The name as the page writes it.
- `price` (number | null, optional): The price the page shows first: Cultura's own price, or the lowest one when the product has variants. Null when the page shows no price.
- `images` (array, optional): Every picture of the product's gallery, main picture first, as https links on cdn.cultura.com.
- `rating` (number | null, optional): Average rating out of 5.
- `category` (string | null, optional): The category path, from the top level down.
- `currency` (string, optional): The currency of the prices: EUR.
- `in_stock` (boolean, optional): True when Cultura itself has it in stock.
- `list_price` (number | null, optional): The price before a discount, when the page shows one.
- `description` (string | null, optional): The product description as plain text.
- `review_count` (integer | null, optional)
- `author_or_brand` (string | null, optional): The line under the name: the author of a book, the brand of other products.
- `marketplace_offers` (integer, optional): How many marketplace sellers offer it.
- `cheapest_marketplace_price` (number | null, optional): The lowest price of a marketplace seller, without shipping.

## FAQ

### What does "Get Cultura product" do?

Read one cultura.com product by its link or product id: name, price in EUR, every picture, stock, rating, category and marketplace offers. On a cloud browser, run it with country "FR": without a French address, Cultura's anti-bot check (DataDome) often blocks the browser. It can still block a run with a French address now and then: run it again.

### How do I automatically get Cultura product on cultura.com?

Ask an AI agent connected to Reduck to run reduck/cultura.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product

### Is there a cultura.com API to get Cultura product?

You do not need one. "Get Cultura product" drives the real cultura.com pages in a browser, so it works whether or not cultura.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, ean, url, name, price, images, rating, category, currency, in_stock, list_price, description, review_count, author_or_brand, marketplace_offers, cheapest_marketplace_price.

### Do I need to be logged in to cultura.com?

No. It only uses pages of cultura.com that are reachable without signing in.

### Does it change anything on cultura.com, or only read data?

It only reads. It looks things up on cultura.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultura.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultura.com/get-product
