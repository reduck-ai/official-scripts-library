# Get incehesap.com product

Automatically get incehesap.com product on incehesap.com. Read one product of incehesap.com, the Turkish electronics shop, from its URL or its product number: name, brand, price in Turkish lira, pictures, labels (for example "Günün Fırsatı"), stock and dispatch lines, whether delivery is free, the installment line, breadcrumb, SKU and barcode, the variants the page links to with their prices, the rating, the review count and the first page of reviews. An out-of-stock product shows no price: price is null and in_stock false.

- Site: incehesap.com
- Address: `reduck/incehesap.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/incehesap.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/incehesap.com/get-product
```

## Input

- `id` (string, optional): The product number (the digits at the end of its URL), when the URL is not known.
- `url` (string, optional): The product's page on incehesap.com, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in Turkish lira. Null when it shows none (out of stock).
- `images` (array, required)
- `rating` (number | null, required)
- `reviews` (array, required): The first page of reviews of the Yorumlar tab (5).
- `currency` (string | null, required)
- `delivery` (string | null, required): The dispatch line, as the page writes it ("21 Aralık Pazartesi'ye kadar kargoda!").
- `condition` (string | null, required): Null: the page states no condition (new products).
- `availability` (string | null, required): The stock box of the page ("Stoktan Kargo"), else its dispatch line. Null when the page shows neither (out of stock: it offers only a back-in-stock alert).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page shows its free delivery box. Null when it shows no delivery price.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `installment` (string | null, optional)
- `free_shipping` (boolean, optional)

## FAQ

### What does "Get incehesap.com product" do?

Read one product of incehesap.com, the Turkish electronics shop, from its URL or its product number: name, brand, price in Turkish lira, pictures, labels (for example "Günün Fırsatı"), stock and dispatch lines, whether delivery is free, the installment line, breadcrumb, SKU and barcode, the variants the page links to with their prices, the rating, the review count and the first page of reviews. An out-of-stock product shows no price: price is null and in_stock false.

### How do I automatically get incehesap.com product on incehesap.com?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/get-product

### Is there a incehesap.com API to get incehesap.com product?

You do not need one. "Get incehesap.com product" drives the real incehesap.com pages in a browser, so it works whether or not incehesap.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, gtin, name, brand, price, badges, images, rating, reviews, currency, delivery, in_stock, variants, condition, breadcrumb, price_text, installment, availability, review_count, free_shipping, shipping_price.

### Do I need to be logged in to incehesap.com?

No. It only uses pages of incehesap.com that are reachable without signing in.

### Does it change anything on incehesap.com, or only read data?

It only reads. It looks things up on incehesap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/incehesap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/incehesap.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/incehesap.com/get-product
