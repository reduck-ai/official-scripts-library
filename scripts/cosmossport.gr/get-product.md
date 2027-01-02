# Get Cosmos Sport product

Automatically get Cosmos Sport product on cosmossport.gr. Fetch one product page of the Greek sports shop Cosmos Sport (cosmossport.gr), by its URL or its id. Returns name, brand, price, the reference price and discount when the page shows them, the shop's offers that lower the price (coupon, for example -20% on 2+ products of a brand, applied in the cart), pictures, stock line, delivery lines and delivery price, sizes on sale with their own price when it differs, colours with their links, labels, promotions, rating, reviews on the page, product codes, breadcrumb and description. availability is the stock line, or the first delivery line when the page has none. shipping_price is the home delivery fee; it is null when the price is above the amount from which the shop delivers free, as that depends on the order: delivery gives the condition. A product that is no longer sold, or an id that leads to another product, fails with an error that says so.

- Site: cosmossport.gr
- Address: `reduck/cosmossport.gr/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cosmossport.gr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/get-product
```

## Input

- `id` (string, optional): The product id (363662), instead of url.
- `url` (string, optional): The product's URL on cosmossport.gr, as search results give it. An /en/ URL returns the page in English.
- `language` (string, optional): Language of the page: Greek (el) or English (en). Default: the language of url, else Greek.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first, before a size is chosen.
- `coupon` (string | null, required): The shop's offers on this product that lower what the shopper pays, with their condition, in the page's words ("Nike: -20% σε 2+ προϊόντα - ΑΥΤΟΜΑΤΑ ΣΤΟ ΚΑΛΑΘΙ ΣΟΥ"), separated by "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, in the page's words, with its price and condition.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the page, or its sold-out line; when it has neither, the first delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The home delivery fee of the delivery line. Null when price is above the amount from which delivery is free, or the page shows no fee.
- `sku` (string | null, optional): The manufacturer's code.
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes on sale. Empty when the product is sold out.
- `colors` (array, optional): The colours of the model, each a product with its own page.
- `labels` (array, optional)
- `reviews` (array, optional): The reviews shown on the page, most recent first.
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The reference price the page shows beside a reduced price. Null when it shows none.
- `promotions` (array, optional): Every info box the page shows under the price, offers and other links.
- `description` (string | null, optional)
- `price_label` (string | null, optional): The word before the price when it depends on the size ("Από", from). Null otherwise.
- `size_advice` (string | null, optional)
- `discount_label` (string | null, optional)
- `delivery_options` (array, optional): Every way to get the order that the page lists, pickup included.
- `list_price_label` (string | null, optional)
- `rating_breakdown` (array, optional)

## FAQ

### What does "Get Cosmos Sport product" do?

Fetch one product page of the Greek sports shop Cosmos Sport (cosmossport.gr), by its URL or its id. Returns name, brand, price, the reference price and discount when the page shows them, the shop's offers that lower the price (coupon, for example -20% on 2+ products of a brand, applied in the cart), pictures, stock line, delivery lines and delivery price, sizes on sale with their own price when it differs, colours with their links, labels, promotions, rating, reviews on the page, product codes, breadcrumb and description. availability is the stock line, or the first delivery line when the page has none. shipping_price is the home delivery fee; it is null when the price is above the amount from which the shop delivers free, as that depends on the order: delivery gives the condition. A product that is no longer sold, or an id that leads to another product, fails with an error that says so.

### How do I automatically get Cosmos Sport product on cosmossport.gr?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/get-product

### Is there a cosmossport.gr API to get Cosmos Sport product?

You do not need one. "Get Cosmos Sport product" drives the real cosmossport.gr pages in a browser, so it works whether or not cosmossport.gr offers an API for this.

### What information do I need to provide?

Optional: id, url, language.

### What does it return?

It returns id, sku, url, name, brand, price, sizes, colors, coupon, images, labels, rating, reviews, currency, delivery, ships_to, condition, reference, breadcrumb, list_price, promotions, description, price_label, size_advice, availability, review_count, discount_label, shipping_price, delivery_options, list_price_label, rating_breakdown.

### Do I need to be logged in to cosmossport.gr?

No. It only uses pages of cosmossport.gr that are reachable without signing in.

### Does it change anything on cosmossport.gr, or only read data?

It only reads. It looks things up on cosmossport.gr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cosmossport.gr/get-product
