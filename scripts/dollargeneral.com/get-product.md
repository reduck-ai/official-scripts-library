# Get Dollar General product

Automatically get Dollar General product on dollargeneral.com. Get one Dollar General (dollargeneral.com) product from its page URL, as the site shows it for its store: name, price, price before a discount, pictures, stock line, rating, review count, description, highlights, size, the deals (offers and digital coupons) it names, and the store the prices and stock are for. Fails when the site cannot show the product.

- Site: dollargeneral.com
- Address: `reduck/dollargeneral.com/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dollargeneral.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/get-product
```

## Input

- `url` (string, required): The product page URL, https://www.dollargeneral.com/p/<name>/<12-digit UPC>, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional)
- `upc` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `offers` (array, optional)
- `rating` (number | null, optional)
- `coupons` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `unit_size` (string | null, optional)
- `highlights` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Dollar General product" do?

Get one Dollar General (dollargeneral.com) product from its page URL, as the site shows it for its store: name, price, price before a discount, pictures, stock line, rating, review count, description, highlights, size, the deals (offers and digital coupons) it names, and the store the prices and stock are for. Fails when the site cannot show the product.

### How do I automatically get Dollar General product on dollargeneral.com?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/get-product

### Is there a dollargeneral.com API to get Dollar General product?

You do not need one. "Get Dollar General product" drives the real dollargeneral.com pages in a browser, so it works whether or not dollargeneral.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, upc, url, name, price, badges, images, offers, rating, coupons, currency, delivery, ships_to, condition, unit_size, highlights, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to dollargeneral.com?

No. It only uses pages of dollargeneral.com that are reachable without signing in.

### Does it change anything on dollargeneral.com, or only read data?

It only reads. It looks things up on dollargeneral.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dollargeneral.com/get-product
