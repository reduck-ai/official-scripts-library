# Get Biltema Norway product

Automatically get Biltema Norway product on biltema.no. Read one product of Biltema's Norwegian shop (biltema.no), from its page URL or its article number (such as 15-886). Returns its name, price in Norwegian kroner with and without VAT, previous price and last day of a price reduction, coupon, multi-buy prices, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. coupon is what to buy to pay less and what it saves, in the shop's words: several of the product, or a mix of products of the same offer. A product sold in several sizes or models lists each one in variants, with its own article number, price, coupon and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist fails with a clear message.

- Site: biltema.no
- Address: `reduck/biltema.no/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.no/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.no/get-product
```

## Input

- `url` (string, optional): The product's page on biltema.no. Give this or article_number.
- `store` (string, optional): The store to show stock for, by its name in Biltema's store picker, such as Arendal or Oslo (Alnabru).
- `article_number` (string, optional): The article number, such as 15-886 or 15886. Give this or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `unit` (string | null, required): The unit of unit_price, such as L.
- `price` (number | null, required): Price of one, with VAT, without the coupon. The lowest of its variants when price_is_from is true.
- `shelf` (string | null, required): The shelf in the store (Hylleplass). Null when no store was given, or with several variants.
- `store` (string | null, required): The store the stock is shown for. Null when none was given.
- `coupon` (string | null, required): What to buy to pay less than price for each, in the shop's words, with what it saves: "Kjøp 3 for 99,90 · Du sparer 10,80" is 3 for 99.90 kr., 10.80 kr. saved. "Blande" in place of "Kjøp" means any products of that offer. With several variants, the offer on those at price: "Mix & Match: 5 for 99,90". Null when the page shows no offer.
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
- `list_price` (number | null, required): The struck-through price (Førpris), the lowest of the last 30 days: it can equal the price. Null when the page shows none.
- `product_id` (string | null, required)
- `unit_price` (number | null, required): Null when the page shows none.
- `description` (string | null, required)
- `replaced_by` (string | null, required): The article number of its replacement. Null when the shop names none.
- `availability` (string | null, required): The stock line, in the shop's words: for the store given, else the number of stores that have the product. With several variants, the line of the first one in stock, else of the first one.
- `deal_ends_on` (string | null, required): The last day of the price reduction, as YYYY-MM-DD. Null when the page shows none.
- `is_clearance` (boolean, required)
- `manufacturer` (string | null, required)
- `plus_deposit` (boolean, required): True when a bottle deposit is added to the price (+ pant).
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
- `is_mix_and_match` (boolean, required): True when the multi-buy price also counts other products of the same offer.
- `is_price_reduced` (boolean, required)

## FAQ

### What does "Get Biltema Norway product" do?

Read one product of Biltema's Norwegian shop (biltema.no), from its page URL or its article number (such as 15-886). Returns its name, price in Norwegian kroner with and without VAT, previous price and last day of a price reduction, coupon, multi-buy prices, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. coupon is what to buy to pay less and what it saves, in the shop's words: several of the product, or a mix of products of the same offer. A product sold in several sizes or models lists each one in variants, with its own article number, price, coupon and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist fails with a clear message.

### How do I automatically get Biltema Norway product on biltema.no?

Ask an AI agent connected to Reduck to run reduck/biltema.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.no/get-product

### Is there a biltema.no API to get Biltema Norway product?

You do not need one. "Get Biltema Norway product" drives the real biltema.no pages in a browser, so it works whether or not biltema.no offers an API for this.

### What information do I need to provide?

Optional: url, store, article_number.

### What does it return?

It returns url, name, unit, price, shelf, store, coupon, images, is_new, rating, category, currency, delivery, ships_to, variants, condition, documents, is_tested, multi_buy, list_price, product_id, unit_price, description, replaced_by, availability, deal_ends_on, is_clearance, manufacturer, plus_deposit, price_ex_vat, restock_date, review_count, is_phased_out, price_is_from, article_number, shipping_price, specifications, stores_in_stock, delivery_options, is_mix_and_match, is_price_reduced.

### Do I need to be logged in to biltema.no?

No. It only uses pages of biltema.no that are reachable without signing in.

### Does it change anything on biltema.no, or only read data?

It only reads. It looks things up on biltema.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.no/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.no/get-product
