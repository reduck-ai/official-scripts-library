# Get Tractor Supply product

Automatically get Tractor Supply product on tractorsupply.com. Get one Tractor Supply product (tractorsupply.com) by its product link: name, brand, SKU, description, price, highest variant price, list price and savings in US dollars, rating, review count, where it is sold, the stock status and quantity the page gives, breadcrumbs, specifications, image, documents and variants. A link that names one variant gives that variant's SKU and price. An unknown product link is refused with an error.

- Site: tractorsupply.com
- Address: `reduck/tractorsupply.com/get-product`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tractorsupply.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/get-product
```

## Input

- `product` (string, required): Tractor Supply product link (the url of a Search Tractor Supply products result), or the part of it after /tsc/product/.

## Output

- `url` (string, required)
- `name` (string, required)
- `images` (array, required)
- `variants` (array, required)
- `documents` (array, required)
- `product_id` (string, required)
- `breadcrumbs` (array, required)
- `specifications` (array, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in US dollars; for a product with variants, the lowest one.
- `rating` (number | null, optional): Average rating out of 5.
- `savings` (number | null, optional)
- `price_max` (number | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional): Description as the site writes it, with its HTML.
- `availability` (string | null, optional): Where the product is sold, as the site writes it.
- `review_count` (integer | null, optional)
- `inventory_status` (string | null, optional): Stock status code the page gives.
- `available_quantity` (number | null, optional)

## FAQ

### What does "Get Tractor Supply product" do?

Get one Tractor Supply product (tractorsupply.com) by its product link: name, brand, SKU, description, price, highest variant price, list price and savings in US dollars, rating, review count, where it is sold, the stock status and quantity the page gives, breadcrumbs, specifications, image, documents and variants. A link that names one variant gives that variant's SKU and price. An unknown product link is refused with an error.

### How do I automatically get Tractor Supply product on tractorsupply.com?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/get-product

### Is there a tractorsupply.com API to get Tractor Supply product?

You do not need one. "Get Tractor Supply product" drives the real tractorsupply.com pages in a browser, so it works whether or not tractorsupply.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, url, name, brand, price, images, rating, savings, variants, documents, price_max, list_price, product_id, breadcrumbs, description, availability, review_count, specifications, inventory_status, available_quantity.

### Do I need to be logged in to tractorsupply.com?

No. It only uses pages of tractorsupply.com that are reachable without signing in.

### Does it change anything on tractorsupply.com, or only read data?

It only reads. It looks things up on tractorsupply.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tractorsupply.com/get-product
