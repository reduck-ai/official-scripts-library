# Get DICK'S product

Automatically get DICK'S product on dickssportinggoods.com. Get the details of one DICK'S Sporting Goods product, with the price and stock of each color and size.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/get-product`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check prices or stock before you buy. You get the name, brand, price range and regular price in US dollars, rating, reviews, description, highlights, specifications and each variant with its price, discount, image and online stock. Give the product's id or link. On a managed browser, set the country to US. No account is needed.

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
- `images` (array, required): The pictures of the page's gallery, main one first, for the color the page shows: the color of the link's color parameter, else the first color swatch.
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required): Every variant of the product, as the site lists them. Two variants can share a color: the site sells both.
- `brand` (string | null, optional)
- `price` (number | null, optional): The lowest price the product sells for now, in US dollars (the site's lowest offer price across its variants). It is the first price of the search card. The product page can first show the price range of the colors at their regular price, and a lower sale price beside the swatch of each color on sale.
- `rating` (number | null, optional): Average stars out of 5.
- `clearance` (boolean, optional)
- `price_max` (number | null, optional): Highest price of the variants, in US dollars.
- `highlights` (array, optional)
- `list_price` (number | null, optional): Lowest regular price before a discount, in US dollars.
- `description` (string | null, optional): The product description as text.
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional)
- `list_price_max` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get DICK'S product" do?

Read one DICK'S Sporting Goods product from its product id or link: name, brand, link, price range and regular price in US dollars, the pictures of its gallery, rating and review count, description, highlights, specifications, and every variant (color, size) with its own sku, price, regular price, discount, image and the quantity the site can ship online. A link with a color parameter gives the pictures of that color. An id or link the site does not know fails with an error that says so. Works on a managed browser without a proxy.

### How do I automatically get DICK'S product on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Is there a dickssportinggoods.com API to get DICK'S product?

You do not need one. "Get DICK'S product" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, rating, currency, variants, clearance, price_max, highlights, list_price, description, product_type, review_count, list_price_max, specifications.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/get-product
