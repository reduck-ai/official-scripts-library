# Get ITOPYA product

Automatically get ITOPYA product on itopya.com. Read one product of itopya.com, the Turkish computer hardware shop, from its link (as search-products returns it) or its product id: name, product code, brand, category path, pictures, price in Turkish lira (the cart price "Sepette" when the page shows one, with the price before it), the struck-through price and the saving the page shows, the price label ("7 Günün En Düşük Fiyatı"), the installment lines, stock ("Stok Tükendi" when sold out, with a null price), the badges (Hızlı Gönderi, Kargo Bedava), free delivery, rating and review count, the short specification table and the other options of the product. A link or id the shop does not know is refused.

- Site: itopya.com
- Address: `reduck/itopya.com/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/itopya.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/itopya.com/get-product
```

## Input

- `id` (string, optional): The product id from search-products (36098). Used when url is not given.
- `url` (string, optional): The product's link on itopya.com, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: itopya.com names no place, its delivery is one promise for Türkiye.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `specs` (array, optional)
- `badges` (array, optional)
- `options` (array, optional)
- `in_stock` (boolean, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_label` (string | null, optional)
- `installments` (array, optional)
- `product_code` (string | null, optional)
- `saving_label` (string | null, optional)
- `cart_price_label` (string | null, optional)
- `price_before_cart` (number | null, optional)

## FAQ

### What does "Get ITOPYA product" do?

Read one product of itopya.com, the Turkish computer hardware shop, from its link (as search-products returns it) or its product id: name, product code, brand, category path, pictures, price in Turkish lira (the cart price "Sepette" when the page shows one, with the price before it), the struck-through price and the saving the page shows, the price label ("7 Günün En Düşük Fiyatı"), the installment lines, stock ("Stok Tükendi" when sold out, with a null price), the badges (Hızlı Gönderi, Kargo Bedava), free delivery, rating and review count, the short specification table and the other options of the product. A link or id the shop does not know is refused.

### How do I automatically get ITOPYA product on itopya.com?

Ask an AI agent connected to Reduck to run reduck/itopya.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/itopya.com/get-product

### Is there a itopya.com API to get ITOPYA product?

You do not need one. "Get ITOPYA product" drives the real itopya.com pages in a browser, so it works whether or not itopya.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, specs, badges, images, rating, options, currency, delivery, in_stock, ships_to, condition, categories, list_price, price_label, availability, installments, product_code, review_count, saving_label, shipping_price, cart_price_label, price_before_cart.

### Do I need to be logged in to itopya.com?

No. It only uses pages of itopya.com that are reachable without signing in.

### Does it change anything on itopya.com, or only read data?

It only reads. It looks things up on itopya.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/itopya.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/itopya.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/itopya.com/get-product
