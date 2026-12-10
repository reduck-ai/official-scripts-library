# Get Sony Electronics US product

Automatically get Sony Electronics US product on electronics.sony.com. Read one product of Sony Electronics' US store (electronics.sony.com) from its URL or its product code (for example wh1000xm6-b, the last part of a product URL). Returns its name, model, price in USD with its text, the original price and saving when it is on offer, stock status and delivery message, whether it can be bought or pre-ordered, the average rating, review count and count per star, its category path, the key feature bullets, description, specifications (name and value), every picture of its gallery, and its options (colour, size…) with each variant's code, URL, price and stock. The reviews themselves load apart: get-product-reviews returns them. An unknown product code is refused.

- Site: electronics.sony.com
- Address: `reduck/electronics.sony.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronics.sony.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product
```

## Input

- `id` (string, optional): The product code, for example wh1000xm6-b (the id of search-products or list_deals). Give url or id.
- `url` (string, optional): The product page, for example https://electronics.sony.com/audio/headphones/headband/p/wh1000xm6-b (the url of search-products or list_deals).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `options` (array, required): The variant pickers of the page (colour, size…). Empty when the product has one variant.
- `currency` (string | null, required)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `rating` (number | null, optional): Out of 5.
- `base_id` (string | null, optional)
- `delivery` (string | null, optional)
- `pre_order` (boolean | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `purchasable` (boolean | null, optional)
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): The store's stock status, for example instock, outofstock, notifyme.
- `original_price` (number | null, optional): The price before the offer, when the product is on offer.
- `specifications` (array, optional)
- `feature_bullets` (array, optional)
- `rating_breakdown` (object, optional): Number of ratings per star, for example {"5": 1546}.
- `saved_amount_text` (string | null, optional)
- `original_price_text` (string | null, optional)

## FAQ

### What does "Get Sony Electronics US product" do?

Read one product of Sony Electronics' US store (electronics.sony.com) from its URL or its product code (for example wh1000xm6-b, the last part of a product URL). Returns its name, model, price in USD with its text, the original price and saving when it is on offer, stock status and delivery message, whether it can be bought or pre-ordered, the average rating, review count and count per star, its category path, the key feature bullets, description, specifications (name and value), every picture of its gallery, and its options (colour, size…) with each variant's code, URL, price and stock. The reviews themselves load apart: get-product-reviews returns them. An unknown product code is refused.

### How do I automatically get Sony Electronics US product on electronics.sony.com?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product

### Is there a electronics.sony.com API to get Sony Electronics US product?

You do not need one. "Get Sony Electronics US product" drives the real electronics.sony.com pages in a browser, so it works whether or not electronics.sony.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, model, price, images, rating, base_id, options, currency, delivery, pre_order, breadcrumb, price_text, description, purchasable, review_count, stock_status, original_price, specifications, feature_bullets, rating_breakdown, saved_amount_text, original_price_text.

### Do I need to be logged in to electronics.sony.com?

No. It only uses pages of electronics.sony.com that are reachable without signing in.

### Does it change anything on electronics.sony.com, or only read data?

It only reads. It looks things up on electronics.sony.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronics.sony.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronics.sony.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronics.sony.com/get-product
