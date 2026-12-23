# Get HKTVmall product

Automatically get HKTVmall product on hktvmall.com. Read one HKTVmall (Hong Kong) product page by its product code (for example B1625001_S_12453437411, the code that Search HKTVmall products returns) or its URL. Returns the code and URL of the page read, name, brand, price in HKD as the page shows it, the price before the discount, the price headings, images, stock line, delivery and return lines, seller, rating, review count and the reviews the page holds, units sold and packing spec.

- Site: hktvmall.com
- Address: `reduck/hktvmall.com/get-product`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hktvmall.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/get-product
```

## Input

- `url` (string, optional): The product page URL on hktvmall.com. Give code or url.
- `code` (string, optional): The product code, for example B1625001_S_12453437411. Give code or url.

## Output

- `url` (string, required)
- `code` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows in large type, in HKD.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first line of the Delivery / Return block, for example "To be Delivered by Hong Kong Suning Flagship Store within 1 - 4 Days".
- `ships_to` (string | null, required): Null: the page names no place for its delivery line; HKTVmall delivers in Hong Kong.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock tag of the page ("Limited stock available"), else its first delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price beside the product.
- `sold` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `list_price` (number | null, optional): The regular price that the price menu of the page holds, in HKD, when it is above price.
- `price_text` (string | null, optional)
- `rating_max` (number, optional)
- `description` (string | null, optional)
- `stock_status` (string | null, optional): The stock state of the page's data, for example InStock or OutOfStock.
- `price_headings` (array, optional): The lines above the price, as the page writes them, for example "HKTV Price Match".
- `delivery_return` (array, optional)

## FAQ

### What does "Get HKTVmall product" do?

Read one HKTVmall (Hong Kong) product page by its product code (for example B1625001_S_12453437411, the code that Search HKTVmall products returns) or its URL. Returns the code and URL of the page read, name, brand, price in HKD as the page shows it, the price before the discount, the price headings, images, stock line, delivery and return lines, seller, rating, review count and the reviews the page holds, units sold and packing spec.

### How do I automatically get HKTVmall product on hktvmall.com?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/get-product

### Is there a hktvmall.com API to get HKTVmall product?

You do not need one. "Get HKTVmall product" drives the real hktvmall.com pages in a browser, so it works whether or not hktvmall.com offers an API for this.

### What information do I need to provide?

Optional: url, code.

### What does it return?

It returns url, code, name, sold, brand, price, images, rating, seller, reviews, currency, delivery, ships_to, condition, list_price, price_text, rating_max, description, availability, review_count, stock_status, price_headings, shipping_price, delivery_return.

### Do I need to be logged in to hktvmall.com?

No. It only uses pages of hktvmall.com that are reachable without signing in.

### Does it change anything on hktvmall.com, or only read data?

It only reads. It looks things up on hktvmall.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hktvmall.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hktvmall.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hktvmall.com/get-product
