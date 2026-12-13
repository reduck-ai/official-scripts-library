# Get Pioneer product

Automatically get Pioneer product on pioneerelectronics.com. Get one product of the Pioneer Electronics USA store (usa.pioneer) from its id (the handle that search-products returns) or its URL. Returns the title, model number (SKU), GTIN, brand, category, description, price and compare-at price in USD, the coupon the page offers, labels, stock line, rating, review count and the reviews the page carries, feature bullets, the rows of the Specs tab, the delivery estimate, the gallery pictures and the variants. An id the store does not have fails with a user error.

- Site: pioneerelectronics.com
- Address: `reduck/pioneerelectronics.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pioneerelectronics.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/get-product
```

## Input

- `id` (string, optional): The product's handle in the store, the last part of its URL, as pioneerelectronics.com/search-products returns it (for example ts-a878). Give id or url.
- `url` (string, optional): The URL of the product page on usa.pioneer (for example https://usa.pioneer/products/ts-a878). Give id or url.

## Output

- `id` (string, required): The product's handle, the last part of its URL.
- `url` (string, required)
- `title` (string, required)
- `sku` (string | null, optional): The model number.
- `deal` (string | null, optional): The coupon the page offers on the product, as the page writes it (for example "Coupon: Apply $40.00 coupon"). Null when there is none.
- `gtin` (string | null, optional): The barcode number (UPC).
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in currency.
- `specs` (object, optional): The rows of the Specs tab, label to value. A value with several lines or items keeps them, one per line or separated by "; ".
- `images` (array, optional): Every picture of the product gallery, main picture first.
- `labels` (array, optional): The badges of the product, for example New.
- `rating` (number | null, optional): Average stars out of 5. Null when nobody reviewed the product.
- `reviews` (array, optional): The reviews the product page carries. Empty when it has none.
- `category` (string | null, optional)
- `currency` (string | null, optional): ISO 4217 code, for example USD.
- `features` (array, optional): The feature bullets of the page.
- `in_stock` (boolean | null, optional): True when the store's offer data says the product is in stock.
- `variants` (array, optional): The variants the product is sold in. One variant with a null title when the product has no options.
- `image_url` (string | null, optional): The main picture of the product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through compare-at price, in currency. Null when the page shows none.
- `price_text` (string | null, optional): The price as the page writes it.
- `product_id` (string | null, optional): The store's numeric id of the product.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line as the page writes it, for example "In stock - Ready to ship".
- `product_type` (string | null, optional): The store's product type, for example Car Speakers.
- `review_count` (integer | null, optional)
- `list_price_text` (string | null, optional)
- `delivery_estimate` (string | null, optional): The delivery dates the page estimates, as it writes them.

## FAQ

### What does "Get Pioneer product" do?

Get one product of the Pioneer Electronics USA store (usa.pioneer) from its id (the handle that search-products returns) or its URL. Returns the title, model number (SKU), GTIN, brand, category, description, price and compare-at price in USD, the coupon the page offers, labels, stock line, rating, review count and the reviews the page carries, feature bullets, the rows of the Specs tab, the delivery estimate, the gallery pictures and the variants. An id the store does not have fails with a user error.

### How do I automatically get Pioneer product on pioneerelectronics.com?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/get-product

### Is there a pioneerelectronics.com API to get Pioneer product?

You do not need one. "Get Pioneer product" drives the real pioneerelectronics.com pages in a browser, so it works whether or not pioneerelectronics.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, deal, gtin, brand, price, specs, title, images, labels, rating, reviews, category, currency, features, in_stock, variants, image_url, breadcrumb, list_price, price_text, product_id, description, availability, product_type, review_count, list_price_text, delivery_estimate.

### Do I need to be logged in to pioneerelectronics.com?

No. It only uses pages of pioneerelectronics.com that are reachable without signing in.

### Does it change anything on pioneerelectronics.com, or only read data?

It only reads. It looks things up on pioneerelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pioneerelectronics.com/get-product
