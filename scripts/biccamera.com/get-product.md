# Get Bic Camera product

Automatically get Bic Camera product on biccamera.com. Read one product of biccamera.com (ビックカメラ.com) from its URL or its item id: name, brand, price in yen, points, pictures, stock of the selected variant, delivery line, rating, review count, the reviews shown on the page and the colour and capacity variants with their price and stock. Prices are in Japanese yen. Fails with cause "blocked" when the site refuses the browser: run it again from another browser.

- Site: biccamera.com
- Address: `reduck/biccamera.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biccamera.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product
```

## Input

- `id` (string, optional): The item id, the number in /bc/item/<id>/ (also id in search-products).
- `url` (string, optional): The product page, e.g. https://www.biccamera.com/bc/item/14459233/

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price with tax, in yen.
- `images` (array, required)
- `rating` (number | null, required)
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, without its order countdown.
- `variants` (array, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line of the selected variant, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the delivery line says delivery is free, else null.
- `brand` (string | null, optional)
- `points` (string | null, optional): The Bic points line as the page writes it.
- `price_text` (string | null, optional)

## FAQ

### What does "Get Bic Camera product" do?

Read one product of biccamera.com (ビックカメラ.com) from its URL or its item id: name, brand, price in yen, points, pictures, stock of the selected variant, delivery line, rating, review count, the reviews shown on the page and the colour and capacity variants with their price and stock. Prices are in Japanese yen. Fails with cause "blocked" when the site refuses the browser: run it again from another browser.

### How do I automatically get Bic Camera product on biccamera.com?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product

### Is there a biccamera.com API to get Bic Camera product?

You do not need one. "Get Bic Camera product" drives the real biccamera.com pages in a browser, so it works whether or not biccamera.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, points, rating, reviews, currency, delivery, variants, condition, price_text, availability, review_count, shipping_price.

### Do I need to be logged in to biccamera.com?

No. It only uses pages of biccamera.com that are reachable without signing in.

### Does it change anything on biccamera.com, or only read data?

It only reads. It looks things up on biccamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biccamera.com/get-product
