# VIOCOM Shop: get product

Automatically get product on shop.viocom.gmbh. Reads one product of the VIOCOM IT shop (shop.viocom.gmbh) from its URL or handle: gross and net price, recommended retail price (UVP), stock, delivery time, SKU, EAN, MPN, pictures, the full spec sheet and the other versions of the model. The shop shows no rating and no reviews. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/get-product
```

## Input

- `url` (string, required): The product page URL (https://shop.viocom.gmbh/products/<handle>), or its handle alone.

## Output

- `ean` (string | null, optional): EAN / GTIN-13.
- `mpn` (string | null, optional): MPN.
- `sku` (string | null, optional): The shop's article number.
- `url` (string, optional): Product page URL.
- `price` (number | null, optional): Price with VAT (gross).
- `specs` (array, optional): The spec sheet, row by row.
- `title` (string | null, optional): Product title.
- `handle` (string, optional): The product handle of the URL.
- `images` (array, optional): All pictures of the gallery.
- `rating` (null, optional): Always null: the shop shows no rating.
- `vendor` (string | null, optional): Brand.
- `reviews` (array, optional): Always empty: the shop shows no review.
- `category` (string | null, optional): Category of the product.
- `currency` (string, optional): EUR.
- `delivery` (string | null, optional): Delivery time in the site's words.
- `in_stock` (boolean | null, optional): From the page's structured data (schema.org availability InStock).
- `condition` (string | null, optional): schema.org item condition, e.g. NewCondition.
- `image_url` (string | null, optional): Main product image.
- `price_net` (number | null, optional): Price without VAT.
- `product_id` (string | null, optional): Shopify product id.
- `variant_id` (string | null, optional): Shopify variant id the buy form adds to the cart.
- `description` (string | null, optional): Product description (from the page's structured data).
- `availability` (string | null, optional): Stock label in the site's words.
- `review_count` (null, optional): Always null: the shop shows no review.
- `other_versions` (array, optional): The other versions of the model the page links to.
- `manufacturer_name` (string | null, optional): The manufacturer's name of the product, as the page shows it.
- `price_before_discount` (number | null, optional): Struck-through recommended retail price with VAT, when the page shows one.
- `price_before_discount_net` (number | null, optional): Struck-through price without VAT.
- `price_before_discount_label` (string | null, optional): The label of the struck-through price in the site's words (UVP).

## FAQ

### What does "VIOCOM Shop: get product" do?

Reads one product of the VIOCOM IT shop (shop.viocom.gmbh) from its URL or handle: gross and net price, recommended retail price (UVP), stock, delivery time, SKU, EAN, MPN, pictures, the full spec sheet and the other versions of the model. The shop shows no rating and no reviews. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

### How do I automatically get product on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/get-product

### Is there a shop.viocom.gmbh API to get product?

You do not need one. "VIOCOM Shop: get product" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, mpn, sku, url, price, specs, title, handle, images, rating, vendor, reviews, category, currency, delivery, in_stock, condition, image_url, price_net, product_id, variant_id, description, availability, review_count, other_versions, manufacturer_name, price_before_discount, price_before_discount_net, price_before_discount_label.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It only reads. It looks things up on shop.viocom.gmbh and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/get-product
