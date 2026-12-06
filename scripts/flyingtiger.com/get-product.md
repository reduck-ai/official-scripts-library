# Get a Flying Tiger product

Automatically get a Flying Tiger product on flyingtiger.com. Get a Flying Tiger Copenhagen product with price, stock, images and variants.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/get-product`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Give it the product's handle or page link. Each variant has its id for add_to_cart, SKU, price and stock. Flying Tiger sells every product itself. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product
```

## Input

- `product` (string, required): The product handle (from search-products) or the link of its page on flyingtiger.com.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `handle` (string, required)
- `in_stock` (boolean, required): Whether at least one variant is in stock.
- `variants` (array, required): The variants the site sells the product in.
- `tags` (array, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The current price, in the currency below.
- `images` (array, optional)
- `seller` (string | null, optional): The seller the site names: Flying Tiger itself.
- `category` (string | null, optional): The product type the site gives.
- `currency` (string | null, optional)
- `list_price` (number | null, optional): The regular price, in the currency above.
- `description` (string | null, optional): The description as the site writes it, in HTML.

## FAQ

### What does "Get a Flying Tiger product" do?

Get one Flying Tiger Copenhagen (flyingtiger.com) product from its handle or its page link: name, link, brand, category, description, price and regular price, currency, whether it is in stock, the seller, tags, images, and its variants with their ids for add_to_cart, SKU, price and stock. Flying Tiger sells every product itself. An unknown handle, or a link that is not a product page, gives an error that says so.

### How do I automatically get a Flying Tiger product on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product

### Is there a flyingtiger.com API to get a Flying Tiger product?

You do not need one. "Get a Flying Tiger product" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, tags, brand, price, handle, images, seller, category, currency, in_stock, variants, list_price, description.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It only reads. It looks things up on flyingtiger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/get-product
