# Get Henry's product

Automatically get Henry's product on henrys.com. Read one product page of Henry's (henrys.com, Canada's camera store) from its URL, as Search Henry's products returns it: name, sku, manufacturer code, brand, price in CAD, the struck-through regular price and the savings when it is on sale, badge, images, online stock line, store line, rating, review count and the reviews the page shows, its options (colour, mount, condition, with the selected one), breadcrumb, description and specifications. condition is the selected condition option (New, Open Box, or a used grade). The page shows no delivery price or line, so shipping_price and delivery are null. A URL that Henry's sends to another product fails with an error that names it; a product that no longer exists fails too.

- Site: henrys.com
- Address: `reduck/henrys.com/get-product`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/henrys.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/henrys.com/get-product
```

## Input

- `url` (string, required): The product page, as Search Henry's products returns it, for example https://www.henrys.com/sony-alpha-a7-iv-body/5637228297.p?color=Black&size=Sony+E&style=New. Its color, size and style pick the option.

## Output

- `id` (string, required): Henry's product record id, in the URL.
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (null, required): Null: Henry's names no delivery place, its delivery is one promise for Canada.
- `condition` (string | null, required)
- `availability` (string | null, required): The online stock line, for example In stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `sku` (string | null, optional)
- `badge` (string | null, optional): The badge on the picture, for example On Sale.
- `brand` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `savings` (number | null, optional)
- `mfr_code` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price, when the product is on sale.
- `description` (string | null, optional)
- `specifications` (array, optional)
- `store_availability` (string | null, optional)

## FAQ

### What does "Get Henry's product" do?

Read one product page of Henry's (henrys.com, Canada's camera store) from its URL, as Search Henry's products returns it: name, sku, manufacturer code, brand, price in CAD, the struck-through regular price and the savings when it is on sale, badge, images, online stock line, store line, rating, review count and the reviews the page shows, its options (colour, mount, condition, with the selected one), breadcrumb, description and specifications. condition is the selected condition option (New, Open Box, or a used grade). The page shows no delivery price or line, so shipping_price and delivery are null. A URL that Henry's sends to another product fails with an error that names it; a product that no longer exists fails too.

### How do I automatically get Henry's product on henrys.com?

Ask an AI agent connected to Reduck to run reduck/henrys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/get-product

### Is there a henrys.com API to get Henry's product?

You do not need one. "Get Henry's product" drives the real henrys.com pages in a browser, so it works whether or not henrys.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, brand, price, images, rating, options, reviews, savings, currency, delivery, mfr_code, ships_to, condition, breadcrumb, list_price, description, availability, review_count, shipping_price, specifications, store_availability.

### Do I need to be logged in to henrys.com?

No. It only uses pages of henrys.com that are reachable without signing in.

### Does it change anything on henrys.com, or only read data?

It only reads. It looks things up on henrys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/henrys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/henrys.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/henrys.com/get-product
