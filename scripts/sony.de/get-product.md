# Get a Sony Store Germany product

Automatically get a Sony Store Germany product on sony.de. Reads one product of the Sony Store Germany from its product code or its link: name, model, description, top features, category, pictures, price, price before a discount, stock, delivery, promotions, the variants of its model (colours, sizes) with their prices, the rating and the reviews the page shows.

- Site: sony.de
- Address: `reduck/sony.de/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product
```

## Input

- `product` (string, required): A Sony Store product code (wh1000xm5b.ce7, the id of search-products), or the link of a product of www.sony.de: a store link (/store/product/...), a permalink, or a product page (/electronics/...?sku=...).

## Output

- `id` (string, optional)
- `url` (string, optional)
- `name` (string | null, optional)
- `model` (string | null, optional): The model the variants share, e.g. wh-1000xm5.
- `price` (number | null, optional): The price the shop asks now.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated the product.
- `saving` (number | null, optional)
- `reviews` (array, optional): The reviews the page shows, newest first; review_count tells how many exist.
- `category` (string | null, optional): The store's category ids, from the top, joined by a colon.
- `currency` (string | null, optional): ISO 4217 code, e.g. EUR.
- `delivery` (string | null, optional)
- `variants` (array, optional): The colours or sizes of the model, each a product code of its own.
- `sony_code` (string | null, optional): e.g. WH1000XM5B.CE7.
- `cta_status` (string | null, optional): The store's state of the buy button, e.g. addToCart.addToCart.
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `stock_level` (integer | null, optional)
- `review_count` (integer, optional)
- `stock_status` (string | null, optional): e.g. inStock, lowStock, outOfStock.
- `top_features` (array, optional): The key features of the model as the page lists them; [FN|...] marks a footnote.
- `original_price` (number | null, optional): The struck-through regular price, when it is higher than the price. Else null.
- `lowest_price_label` (string | null, optional): What the shop calls the price before the discount, e.g. "Niedrigster 30-Tage-Preis".
- `original_price_text` (string | null, optional)

## FAQ

### What does "Get a Sony Store Germany product" do?

Reads one product of the Sony Store Germany from its product code or its link: name, model, description, top features, category, pictures, price, price before a discount, stock, delivery, promotions, the variants of its model (colours, sizes) with their prices, the rating and the reviews the page shows.

### How do I automatically get a Sony Store Germany product on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product

### Is there a sony.de API to get a Sony Store Germany product?

You do not need one. "Get a Sony Store Germany product" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, model, price, images, rating, saving, reviews, category, currency, delivery, variants, sony_code, cta_status, price_text, promotions, description, stock_level, review_count, stock_status, top_features, original_price, lowest_price_label, original_price_text.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It only reads. It looks things up on sony.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/get-product
