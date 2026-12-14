# Get a Reebelo US product

Automatically get a Reebelo US product on reebelo.com. Get one product of Reebelo US (reebelo.com, refurbished and new tech) from its URL or its SKU id: title, model, brand, category, price (buyer protection fee included) and the struck-through new price, stock, seller, delivery estimate, its attributes (storage, color, condition, carrier, battery), every other option of the product with its price and SKU id, images, GTIN, description, specifications, key features, the model's rating, review count and star percentages, and the latest reviews shown on the page. A SKU id the site no longer sells is refused, not swapped for another SKU.

- Site: reebelo.com
- Address: `reduck/reebelo.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product
```

## Input

- `id` (string, optional): The SKU id (sku-…) from search-products or list_deals. Used alone, or to check the SKU of url.
- `url` (string, optional): The product page URL, https://reebelo.com/collections/<product>?skuId=<id>, as search-products and list_deals return it. Without skuId, the page's default SKU is returned.

## Output

- `id` (string, required)
- `url` (string, required)
- `title` (string, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, buyer protection fee included.
- `stock` (integer | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5, for the product model.
- `seller` (string | null, optional)
- `options` (array, optional): Every SKU of the product the page offers, with its attributes and price.
- `reviews` (array, optional): The reviews on the page (the latest few); get-product-reviews returns them all.
- `category` (string | null, optional)
- `currency` (string, optional)
- `delivery` (object | null, optional)
- `features` (array, optional)
- `in_stock` (boolean, optional)
- `image_url` (string | null, optional)
- `attributes` (array, optional): The options of this SKU: storage, color, condition, carrier, battery.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price of the item new, when the page shows one.
- `description` (string | null, optional): Markdown.
- `product_name` (string | null, optional)
- `review_count` (integer | null, optional)
- `specifications` (array, optional)
- `star_percentages` (object | null, optional)
- `buyer_protection_fee` (number | null, optional): The part of the price that is Reebelo's buyer protection fee.

## FAQ

### What does "Get a Reebelo US product" do?

Get one product of Reebelo US (reebelo.com, refurbished and new tech) from its URL or its SKU id: title, model, brand, category, price (buyer protection fee included) and the struck-through new price, stock, seller, delivery estimate, its attributes (storage, color, condition, carrier, battery), every other option of the product with its price and SKU id, images, GTIN, description, specifications, key features, the model's rating, review count and star percentages, and the latest reviews shown on the page. A SKU id the site no longer sells is refused, not swapped for another SKU.

### How do I automatically get a Reebelo US product on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product

### Is there a reebelo.com API to get a Reebelo US product?

You do not need one. "Get a Reebelo US product" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, brand, price, stock, title, images, rating, seller, options, reviews, category, currency, delivery, features, in_stock, image_url, attributes, breadcrumb, list_price, description, product_name, review_count, specifications, star_percentages, buyer_protection_fee.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It only reads. It looks things up on reebelo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/get-product
