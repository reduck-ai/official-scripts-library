# Get BuyDig product

Automatically get BuyDig product on buydig.com. Read one BuyDig.com product page from its URL or its SKU (as search-products and list_deals return them). Returns the SKU, MPN, brand, title, canonical URL, price, list price and the saving as the site writes it when it shows them, stock and availability notes, the gallery pictures, the description, and the rating and review count the page shows.

- Site: buydig.com
- Address: `reduck/buydig.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product
```

## Input

- `sku` (string, optional): BuyDig's item code (the part of a product URL after /shop/product/). Use it or url.
- `url` (string, optional): The product's buydig.com URL.

## Output

- `sku` (string, required)
- `url` (string, required): The canonical URL the page declares.
- `title` (string, required)
- `images` (array, required)
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): US dollars.
- `stock` (string | null, optional): The stock note as the page writes it.
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Price before the discount, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `price_labels` (string | null, optional): The labels and amounts over the price as the site writes them, such as List Price ... You Save $101.99 (22%).
- `review_count` (integer | null, optional)

## FAQ

### What does "Get BuyDig product" do?

Read one BuyDig.com product page from its URL or its SKU (as search-products and list_deals return them). Returns the SKU, MPN, brand, title, canonical URL, price, list price and the saving as the site writes it when it shows them, stock and availability notes, the gallery pictures, the description, and the rating and review count the page shows.

### How do I automatically get BuyDig product on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product

### Is there a buydig.com API to get BuyDig product?

You do not need one. "Get BuyDig product" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns mpn, sku, url, brand, price, stock, title, images, rating, currency, image_url, list_price, price_text, description, availability, price_labels, review_count.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It only reads. It looks things up on buydig.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/get-product
