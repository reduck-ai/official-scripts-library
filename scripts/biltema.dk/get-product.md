# Get Biltema Denmark product

Automatically get Biltema Denmark product on biltema.dk. Read one product of Biltema's Danish shop (biltema.dk), from its page URL or its article number (such as 15-221). Returns its name, price in Danish kroner with and without VAT, previous price and last day of a price reduction, coupon, multi-buy prices, bottle deposit, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. price is what one costs, without the deposit; coupon is what to buy to pay less and what it saves, in the shop's words: several of the product, or a mix of products of the same offer. A product sold in several sizes or models lists each one in variants, with its own article number, price, coupon and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. The texts are in Danish, also when the URL is that of the shop's English page. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist, or a product the shop no longer offers, fails with a clear message.

- Site: biltema.dk
- Address: `reduck/biltema.dk/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.dk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.dk/get-product
```

## Input

- `url` (string, optional): The product's page on biltema.dk. Give this or article_number.
- `store` (string, optional): The store to show stock for, by its name in Biltema's store picker, such as Odense or Aalborg.
- `article_number` (string, optional): The article number, such as 15-221 or 15221. Give this or url.

## Output

- `url` (string, required)
- `name` (string, required)
- `unit` (string | null, required): The unit of unit_price, such as L.
- `price` (number | null, required): Price of one, with VAT, without the coupon and the deposit. The lowest of its variants when price_is_from is true.
- `shelf` (string | null, required): The shelf in the store (Hyldeplads). Null when no store was given, or with several variants.
- `store` (string | null, required): The store the stock is shown for. Null when none was given.
- `coupon` (string | null, required): What to buy to pay less than price for each, in the shop's words, with what it saves: "Køb 5 til 129,- · Du sparer 20,50" is 5 for 129 kr., 20.50 kr. saved. "Mix" in place of "Køb" means any products of that offer. With several variants, the offer on those at price: "Mix & Match: 5 til 99,90". Null when the page shows no offer.
- `images` (array, required)
- `is_new` (boolean, required)
- `rating` (number | null, required): Null: the shop shows no rating.
- `deposit` (number | null, required): The bottle deposit (Pant), in currency, that comes on top of price. Null when there is none, or with several variants.
- `category` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: products are collected in a store.
- `ships_to` (string | null, required): The store the page names, where the product is collected. Null when no store was given.
- `variants` (array, required): The sizes or models of the product. Empty when there is only one.
- `condition` (string | null, required): Null: the shop states no condition.
- `documents` (array, required): Manuals and other files of the product.
- `is_tested` (boolean, required)
- `multi_buy` (array, required): The price for several of the product. Empty when there is none.
- `list_price` (number | null, required): The price before the reduction (Tidligere pris). Null when the page shows none.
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

### What does "Get Biltema Denmark product" do?

Read one product of Biltema's Danish shop (biltema.dk), from its page URL or its article number (such as 15-221). Returns its name, price in Danish kroner with and without VAT, previous price and last day of a price reduction, coupon, multi-buy prices, bottle deposit, price per unit, pictures, stock line, category path, description, specifications, manuals and manufacturer. price is what one costs, without the deposit; coupon is what to buy to pay less and what it saves, in the shop's words: several of the product, or a mix of products of the same offer. A product sold in several sizes or models lists each one in variants, with its own article number, price, coupon and stock line; price is then the lowest one. Give a store by its name to get the stock, the shelf and the restock date in that store: without one, the stock line counts the stores that have the product. The texts are in Danish, also when the URL is that of the shop's English page. Biltema has no home delivery and no product ratings, so those fields are null. An article number or URL that does not exist, or a product the shop no longer offers, fails with a clear message.

### How do I automatically get Biltema Denmark product on biltema.dk?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/get-product

### Is there a biltema.dk API to get Biltema Denmark product?

You do not need one. "Get Biltema Denmark product" drives the real biltema.dk pages in a browser, so it works whether or not biltema.dk offers an API for this.

### What information do I need to provide?

Optional: url, store, article_number.

### What does it return?

It returns url, name, unit, price, shelf, store, coupon, images, is_new, rating, deposit, category, currency, delivery, ships_to, variants, condition, documents, is_tested, multi_buy, list_price, product_id, unit_price, description, replaced_by, availability, deal_ends_on, is_clearance, manufacturer, price_ex_vat, restock_date, review_count, is_phased_out, price_is_from, article_number, shipping_price, specifications, stores_in_stock, delivery_options, is_price_reduced.

### Do I need to be logged in to biltema.dk?

No. It only uses pages of biltema.dk that are reachable without signing in.

### Does it change anything on biltema.dk, or only read data?

It only reads. It looks things up on biltema.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.dk/get-product
