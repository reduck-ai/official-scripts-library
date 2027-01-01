# Get Huawei Mexico product

Automatically get Huawei Mexico product on consumer.huawei.com. Reads one product of the Huawei Mexico online store (consumer.huawei.com/mx) from the link of its store page, as List Huawei Mexico store deals and Search Huawei Mexico products return it (a variant can be chosen with the productId and skuCode of the link). Returns the page's name, subtitle (the selected variant's full name), badge, price and crossed-out regular price in Mexican pesos with the saving line, the dispatch line when the page shows one, the selected options (size, colour), pictures, the rating and review count, and the reviews the page loads.

- Site: consumer.huawei.com
- Address: `reduck/consumer.huawei.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumer.huawei.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/get-product
```

## Input

- `url` (string, required): The store page of the product on consumer.huawei.com/mx, for example https://consumer.huawei.com/mx/offer/wearables/watch-gt7-buy/?productId=10052976330390&skuCode=806013010029203.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Every line of the product's promotions panel (coupons, financing, gifts), as the page writes it without its links, joined by '; '. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place; its delivery promise is one for all of Mexico.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `badge` (string | null, optional)
- `saving` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `subtitle` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `promotions` (array, optional): The lines of the product's promotions panel, one per entry.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Huawei Mexico product" do?

Reads one product of the Huawei Mexico online store (consumer.huawei.com/mx) from the link of its store page, as List Huawei Mexico store deals and Search Huawei Mexico products return it (a variant can be chosen with the productId and skuCode of the link). Returns the page's name, subtitle (the selected variant's full name), badge, price and crossed-out regular price in Mexican pesos with the saving line, the dispatch line when the page shows one, the selected options (size, colour), pictures, the rating and review count, and the reviews the page loads.

### How do I automatically get Huawei Mexico product on consumer.huawei.com?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/get-product

### Is there a consumer.huawei.com API to get Huawei Mexico product?

You do not need one. "Get Huawei Mexico product" drives the real consumer.huawei.com pages in a browser, so it works whether or not consumer.huawei.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, badge, price, coupon, images, rating, saving, options, reviews, currency, delivery, ships_to, subtitle, condition, list_price, price_text, product_id, promotions, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to consumer.huawei.com?

No. It only uses pages of consumer.huawei.com that are reachable without signing in.

### Does it change anything on consumer.huawei.com, or only read data?

It only reads. It looks things up on consumer.huawei.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumer.huawei.com/get-product
