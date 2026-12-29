# Get an amiami.jp product

Automatically get an amiami.jp product on amiami.jp. One product of the AmiAmi online shop (amiami.jp), from its page URL or its product code (gcode, or scode for a used item): name, price in yen, reference price, discount, points, sale status and pictures. Throws when the product does not exist.

- Site: amiami.jp
- Address: `reduck/amiami.jp/get-product`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amiami.jp/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amiami.jp/get-product
```

## Input

- `id` (string, optional): A gcode such as FIGURE-212370, or an scode for a used item
- `url` (string, optional)

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (null, optional)
- `images` (array, optional)
- `points` (string | null, optional)
- `rating` (null, optional)
- `currency` (string | null, optional)
- `delivery` (null, optional)
- `discount` (string | null, optional)
- `ships_to` (null, optional)
- `condition` (string | null, optional)
- `catch_copy` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (null, optional)
- `shipping_price` (null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get an amiami.jp product" do?

One product of the AmiAmi online shop (amiami.jp), from its page URL or its product code (gcode, or scode for a used item): name, price in yen, reference price, discount, points, sale status and pictures. Throws when the product does not exist.

### How do I automatically get an amiami.jp product on amiami.jp?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/get-product

### Is there a amiami.jp API to get an amiami.jp product?

You do not need one. "Get an amiami.jp product" drives the real amiami.jp pages in a browser, so it works whether or not amiami.jp offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, coupon, images, points, rating, currency, delivery, discount, ships_to, condition, catch_copy, list_price, price_text, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to amiami.jp?

No. It only uses pages of amiami.jp that are reachable without signing in.

### Does it change anything on amiami.jp, or only read data?

It only reads. It looks things up on amiami.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amiami.jp/get-product
