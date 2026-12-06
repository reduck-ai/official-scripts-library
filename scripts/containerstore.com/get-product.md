# Get Container Store product

Automatically get Container Store product on containerstore.com. Get the details of one Container Store product: price, options and every variant with size and shipping status.

- Site: containerstore.com
- Address: `reduck/containerstore.com/get-product`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product on containerstore.com from its id or link. You get the name, brand, category, price and list price, description, images, and each variant with its price in US dollars, dimensions and shipping status. An unknown id gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/containerstore.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product
```

## Input

- `product` (string, required): Product id (the productId in a product link, for example 10022942), as Search Container Store products gives it, or the product link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first, in USD: the sale price of the variant the page opens on (selected_variant_id), for the unit its price text names (each or package). Null when the page shows no price.
- `images` (array, required): The pictures of the page's gallery: those of the selected variant first, then those of the product. Video previews are left out.
- `currency` (string | null, required): The currency of price, as a code: USD. Null when price is null.
- `variants` (array, required)
- `brand` (string | null, optional)
- `on_sale` (boolean | null, optional)
- `options` (array, optional)
- `category` (string | null, optional)
- `price_text` (string | null, optional): The price range of all variants, as the site writes it, for example "$5.59 - $86.30/ea.".
- `description` (string | null, optional)
- `list_price_text` (string | null, optional): The regular price range of all variants, as the site writes it.
- `selected_variant_id` (string | null, optional): The variant (SKU) the page opens on, whose price is price.

## FAQ

### What does "Get Container Store product" do?

Get one product of The Container Store (containerstore.com, US) by its id or link: name, brand, category, price and list price, description, images, its options (color, size and others) and every variant with its options, price in USD, dimensions and shipping status. An id that the site does not have gives an error that says so.

### How do I automatically get Container Store product on containerstore.com?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product

### Is there a containerstore.com API to get Container Store product?

You do not need one. "Get Container Store product" drives the real containerstore.com pages in a browser, so it works whether or not containerstore.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, on_sale, options, category, currency, variants, price_text, description, list_price_text, selected_variant_id.

### Do I need to be logged in to containerstore.com?

No. It only uses pages of containerstore.com that are reachable without signing in.

### Does it change anything on containerstore.com, or only read data?

It only reads. It looks things up on containerstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/containerstore.com/get-product
