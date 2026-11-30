# Get DICK'S product

Automatically get DICK'S product on dickssportinggoods.com. Read one DICK'S Sporting Goods product page from its product id or link: name, brand, link, price range and regular price in US dollars, rating and review count, description, highlights, specifications, and every variant (color, size) with its own sku, price, regular price, discount, image and the quantity the site can ship online. An id or link the site does not know fails with an error that says so. On a managed browser, set country US: the site refuses datacenter addresses.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/get-product`
- Updated: 2026-11-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dickssportinggoods.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product
```

## Input

- `product` (string, required): The product id (for example 17YETARMBLR30WMGSODR, as Search DICK'S products returns it) or a www.dickssportinggoods.com product link (/p/...).

## Output

- `id` (string, required): The site's product id.
- `url` (string, required)
- `name` (string, required)
- `variants` (array, required): Every variant of the product, as the site lists them. Two variants can share a color: the site sells both.
- `brand` (string | null, optional)
- `price` (number | null, optional): Lowest price of the variants, in US dollars.
- `rating` (number | null, optional): Average stars out of 5.
- `clearance` (boolean, optional)
- `price_max` (number | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): Lowest regular price before a discount, in US dollars.
- `description` (string | null, optional): The product description as text.
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `list_price_max` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get DICK'S product" do?

Read one DICK'S Sporting Goods product page from its product id or link: name, brand, link, price range and regular price in US dollars, rating and review count, description, highlights, specifications, and every variant (color, size) with its own sku, price, regular price, discount, image and the quantity the site can ship online. An id or link the site does not know fails with an error that says so. On a managed browser, set country US: the site refuses datacenter addresses.

### How do I automatically get DICK'S product on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Is there a dickssportinggoods.com API to get DICK'S product?

You do not need one. "Get DICK'S product" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, rating, variants, clearance, price_max, highlights, list_price, description, product_type, review_count, list_price_max, specifications.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/get-product
