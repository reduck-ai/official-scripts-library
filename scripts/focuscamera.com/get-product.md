# Get a Focus Camera product

Automatically get a Focus Camera product on focuscamera.com. Get one product of Focus Camera (focuscamera.com) from its link or its handle (as search-products and list_deals return them): id, title, brand and breadcrumb categories, vendor and product type as the shop records them, item number, price and the struck-through price before a discount in US dollars with the savings line as the page writes it, stock status, the page's labels (for example Best Seller, Sale), customer rating and review count, description, the specification table, every picture, and each variant with its id, name, price and item number. Colours sold as separate products are not variants. A link or handle with no product is refused; a rate limit from the site is reported as such.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product
```

## Input

- `product` (string, required): The product's link (https://focuscamera.com/products/<handle>) or its handle.

## Output

- `url` (string, required)
- `product_id` (string, required): The Shopify product id.
- `sku` (string | null, optional): The item number of the selected variant.
- `brand` (string | null, optional): The brand the page shows above the title.
- `price` (number | null, optional): The price now, in US dollars.
- `title` (string | null, optional)
- `badges` (array, optional): The page's labels, as written.
- `handle` (string, optional)
- `images` (array, optional): Every picture of the product, full size.
- `rating` (number | null, optional): The average customer rating out of 5; null when the product has no rating or it could not be read.
- `vendor` (string | null, optional): The vendor the shop records for the product (often its distributor).
- `currency` (string, optional)
- `variants` (array, optional)
- `categories` (array, optional): The page's breadcrumb, from the top category down.
- `list_price` (number | null, optional): The struck-through price before the discount, in US dollars, when the page shows one.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock status as the page writes it, for example In Stock.
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional): The number of customer reviews; null when it could not be read.
- `savings_text` (string | null, optional): The savings line as the page writes it, for example 22% OFF • SAVE $200.00.
- `specifications` (array, optional): The rows of the specification table, as the page writes them.

## FAQ

### What does "Get a Focus Camera product" do?

Get one product of Focus Camera (focuscamera.com) from its link or its handle (as search-products and list_deals return them): id, title, brand and breadcrumb categories, vendor and product type as the shop records them, item number, price and the struck-through price before a discount in US dollars with the savings line as the page writes it, stock status, the page's labels (for example Best Seller, Sale), customer rating and review count, description, the specification table, every picture, and each variant with its id, name, price and item number. Colours sold as separate products are not variants. A link or handle with no product is refused; a rate limit from the site is reported as such.

### How do I automatically get a Focus Camera product on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product

### Is there a focuscamera.com API to get a Focus Camera product?

You do not need one. "Get a Focus Camera product" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, url, brand, price, title, badges, handle, images, rating, vendor, currency, variants, categories, list_price, product_id, description, availability, product_type, review_count, savings_text, specifications.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It only reads. It looks things up on focuscamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/get-product
