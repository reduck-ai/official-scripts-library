# Get H&M product

Automatically get H&M product on hm.com. Read one product page of an H&M shop (France, United States or Germany, chosen with market) by product id, variant id or link: name, brand, description, price and list price as the page shows them, currency, rating and review count, breadcrumb, images, the sizes of this color each with the variant id to pass to Add H&M product to cart and whether it is in stock, and the other colors with their own product ids. A campaign price can apply only at checkout or above a cart total, so the cart can show a different price. A product id that does not exist, or a link of another shop than market, fails with an error that says so.

- Site: hm.com
- Address: `reduck/hm.com/get-product`
- Updated: 2026-11-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hm.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hm.com/get-product
```

## Input

- `product` (string, required): Product id (10 digits, for example 0685816001; it includes the color), variant id (13 digits, product id plus size code) or a link to an H&M product page of the same market. Ids come from Search H&M products.
- `market` (string, optional): The H&M shop: fr_fr (France, EUR), en_us (United States, USD) or de_de (Germany, EUR). A product id is the same in every shop, but its name, price and stock are those of the shop.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `market` (string, required)
- `currency` (string | null, required)
- `available` (boolean, required)
- `breadcrumb` (array, required)
- `image_urls` (array, required)
- `list_price` (number | null, required)
- `product_id` (string, required)
- `other_colors` (array, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `rating` (number | null, optional)
- `description` (string | null, optional)
- `review_count` (integer | null, optional)

## FAQ

### What does "Get H&M product" do?

Read one product page of an H&M shop (France, United States or Germany, chosen with market) by product id, variant id or link: name, brand, description, price and list price as the page shows them, currency, rating and review count, breadcrumb, images, the sizes of this color each with the variant id to pass to Add H&M product to cart and whether it is in stock, and the other colors with their own product ids. A campaign price can apply only at checkout or above a cart total, so the cart can show a different price. A product id that does not exist, or a link of another shop than market, fails with an error that says so.

### How do I automatically get H&M product on hm.com?

Ask an AI agent connected to Reduck to run reduck/hm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/get-product

### Is there a hm.com API to get H&M product?

You do not need one. "Get H&M product" drives the real hm.com pages in a browser, so it works whether or not hm.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: market.

### What does it return?

It returns url, name, brand, color, price, sizes, market, rating, currency, available, breadcrumb, image_urls, list_price, product_id, description, other_colors, review_count.

### Do I need to be logged in to hm.com?

No. It only uses pages of hm.com that are reachable without signing in.

### Does it change anything on hm.com, or only read data?

It only reads. It looks things up on hm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hm.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hm.com/get-product
