# Get Mattress Firm product

Automatically get Mattress Firm product on mattressfirm.com. Read one product page of mattressfirm.com from its URL (as search-products returns it, with or without its variantid). Returns the product and variant ids, name, brand, the price of the selected size and the price before a discount in USD, every picture, rating and review count, whether the selected variant is out of stock, the delivery service and its price, the promotion line, the sizes and colours with their own prices and variant ids, comfort, sleep positions, benefits, description and breadcrumb. A URL that leads to another product is refused and names it.

- Site: mattressfirm.com
- Address: `reduck/mattressfirm.com/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mattressfirm.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.mattressfirm.com/signature-gel-memory-foam-pillow/5637370326.p?variantid=5637370329. The variantid picks the size or colour; without it the page's default.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery service the page names, e.g. "Free Shipping".
- `condition` (string | null, required)
- `variant_id` (string | null, required)
- `availability` (string | null, required): Null: the page draws its stock and delivery dates after it loads, from a request this script does not read; see out_of_stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `comfort` (array, optional)
- `subhead` (string | null, optional)
- `benefits` (array, optional)
- `promotion` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `out_of_stock` (boolean | null, optional): The site's out-of-stock flag of the selected variant.
- `delivery_type` (string | null, optional): e.g. Parcel, White Glove.
- `lead_time_days` (string | null, optional)
- `sleep_positions` (array, optional)

## FAQ

### What does "Get Mattress Firm product" do?

Read one product page of mattressfirm.com from its URL (as search-products returns it, with or without its variantid). Returns the product and variant ids, name, brand, the price of the selected size and the price before a discount in USD, every picture, rating and review count, whether the selected variant is out of stock, the delivery service and its price, the promotion line, the sizes and colours with their own prices and variant ids, comfort, sleep positions, benefits, description and breadcrumb. A URL that leads to another product is refused and names it.

### How do I automatically get Mattress Firm product on mattressfirm.com?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/get-product

### Is there a mattressfirm.com API to get Mattress Firm product?

You do not need one. "Get Mattress Firm product" drives the real mattressfirm.com pages in a browser, so it works whether or not mattressfirm.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, size, brand, color, price, sizes, colors, images, rating, comfort, subhead, benefits, currency, delivery, condition, promotion, breadcrumb, list_price, variant_id, description, availability, out_of_stock, review_count, delivery_type, lead_time_days, shipping_price, sleep_positions.

### Do I need to be logged in to mattressfirm.com?

No. It only uses pages of mattressfirm.com that are reachable without signing in.

### Does it change anything on mattressfirm.com, or only read data?

It only reads. It looks things up on mattressfirm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mattressfirm.com/get-product
