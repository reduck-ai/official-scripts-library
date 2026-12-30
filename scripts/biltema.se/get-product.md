# Get Biltema Sweden product

Automatically get Biltema Sweden product on biltema.se. Read one product of Biltema's Swedish shop (biltema.se), from its page URL or its article number (such as 15-886). Returns its name, price in Swedish kronor with and without VAT, previous price and last day of a price reduction, multi-buy prices, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. A product sold in several sizes or models lists each one in variants, with its own article number, price and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist fails with a clear message.

- Site: biltema.se
- Address: `reduck/biltema.se/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.se/get-product
```

## Input

- `url` (string, optional): The product's page on biltema.se. Give this or article_number.
- `store` (string, optional): The store to show stock for, by its name in Biltema's store picker, such as Uppsala or Malmö (Svågertorp).
- `article_number` (string, optional): The article number, such as 15-886 or 15886. Give this or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `unit` (string | null, required): The unit of unit_price, such as L.
- `price` (number | null, required): Price with VAT. The lowest of its variants when price_is_from is true.
- `shelf` (string | null, required): The shelf in the store (Hyllplats). Null when no store was given, or with several variants.
- `store` (string | null, required): The store the stock is shown for. Null when none was given.
- `coupon` (string | null, required): What the shopper buys to pay less, as the page writes it, such as "3 för 89,90" (3 for 89.90 kr). Null when the product has none, or with several variants: each variant gives its own in multi_buy. Biltema has no discount codes.
- `images` (array, required)
- `is_new` (boolean, required)
- `rating` (number | null, required): Null: the shop shows no rating.
- `category` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: products are collected in a store.
- `ships_to` (string | null, required): The store the page names, where the product is collected. Null when no store was given.
- `variants` (array, required): The sizes or models of the product. Empty when there is only one.
- `condition` (string | null, required): Null: the shop states no condition.
- `documents` (array, required): Manuals and other files of the product.
- `is_tested` (boolean, required)
- `multi_buy` (array, required): The price for several of the product. Empty when there is none.
- `list_price` (number | null, required): The price before the reduction (Tidigare pris). Null when the page shows none.
- `product_id` (string | null, required)
- `unit_price` (number | null, required): Null when the page shows none.
- `description` (string | null, required)
- `replaced_by` (string | null, required): The article number of its replacement. Null when the shop names none.
- `availability` (string | null, required): The stock line, in the shop's words: for the store given, else the number of stores that have the product. With several variants, the line of the first one in stock, else of the first one.
- `deal_ends_on` (string | null, required): The last day of the price reduction, as YYYY-MM-DD. Null when the page shows none.
- `is_clearance` (boolean, required)
- `manufacturer` (string | null, required)
- `price_ex_vat` (number | null, required): Null when the product has several variants.
- `restock_date` (string | null, required): When the store expects the product again, as YYYY-MM-DD. Null when the page gives no date.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `is_phased_out` (boolean, required): True when the shop no longer restocks the product or any of its variants.
- `price_is_from` (boolean, required)
- `article_number` (string | null, required): Null when the product has several variants, which each have their own.
- `shipping_price` (number | null, required): Null: products are collected in a store.
- `specifications` (array, required)
- `stores_in_stock` (array, required): The stores that have the product, or at least one of its variants.
- `delivery_options` (array, required): How the product can be had, in the shop's words.
- `is_price_reduced` (boolean, required)

## FAQ

### What does "Get Biltema Sweden product" do?

Read one product of Biltema's Swedish shop (biltema.se), from its page URL or its article number (such as 15-886). Returns its name, price in Swedish kronor with and without VAT, previous price and last day of a price reduction, multi-buy prices, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. A product sold in several sizes or models lists each one in variants, with its own article number, price and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist fails with a clear message.

### How do I automatically get Biltema Sweden product on biltema.se?

Ask an AI agent connected to Reduck to run reduck/biltema.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.se/get-product

### Is there a biltema.se API to get Biltema Sweden product?

You do not need one. "Get Biltema Sweden product" drives the real biltema.se pages in a browser, so it works whether or not biltema.se offers an API for this.

### What information do I need to provide?

Optional: url, store, article_number.

### What does it return?

It returns url, name, unit, price, shelf, store, coupon, images, is_new, rating, category, currency, delivery, ships_to, variants, condition, documents, is_tested, multi_buy, list_price, product_id, unit_price, description, replaced_by, availability, deal_ends_on, is_clearance, manufacturer, price_ex_vat, restock_date, review_count, is_phased_out, price_is_from, article_number, shipping_price, specifications, stores_in_stock, delivery_options, is_price_reduced.

### Do I need to be logged in to biltema.se?

No. It only uses pages of biltema.se that are reachable without signing in.

### Does it change anything on biltema.se, or only read data?

It only reads. It looks things up on biltema.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.se/get-product
