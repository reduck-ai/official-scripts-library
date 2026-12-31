# Get Carrefour Romania product

Automatically get Carrefour Romania product on carrefour.ro. Read one Carrefour.ro (Romania) product page from its link or its product id (as Search Carrefour Romania products returns them): product code, name, brand, price in lei (RON) with the struck-through price, the price for holders of the Act for Good loyalty card, the coupon or code that lowers the price with its condition and dates, unit price, the returnable-packaging deposit when there is one, pictures, availability (the page's stock message, else its delivery line), delivery lines with their dates and costs, review count, options (colour, size) and variants with their prices, specifications, description and category path. A coupon that the purchase earns for a later one is only in badges. shipping_price is null when the cost depends on the size of the order, as the delivery lines then say. The page shows no average rating and no review text: Search Carrefour Romania products gives the rating. A product no longer sold has no price, and availability says so. An unknown product fails with cause "not_found". Texts are in Romanian.

- Site: carrefour.ro
- Address: `reduck/carrefour.ro/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/get-product
```

## Input

- `id` (string, optional): The id a search or the deals return, not the product code. Pass this or url.
- `url` (string, optional): A carrefour.ro/produse/ link. Pass this or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional): The words of the badges. A badge that names a coupon while coupon is null is a coupon that the purchase earns for a later one: it does not lower this price.
- `coupon` (string | null, optional): What to do to pay less than price (a coupon, a code to type, loyalty points) and what it saves, in the site's words, with its condition and dates. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `deposit` (string | null, optional): The refundable deposit the shop adds to price for returnable packaging, as the page writes it.
- `details` (array, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_note` (string | null, optional): The page's note under the price, with the dates it holds for when it gives them.
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `loyalty_price` (number | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `price_with_deposit` (number | null, optional)

## FAQ

### What does "Get Carrefour Romania product" do?

Read one Carrefour.ro (Romania) product page from its link or its product id (as Search Carrefour Romania products returns them): product code, name, brand, price in lei (RON) with the struck-through price, the price for holders of the Act for Good loyalty card, the coupon or code that lowers the price with its condition and dates, unit price, the returnable-packaging deposit when there is one, pictures, availability (the page's stock message, else its delivery line), delivery lines with their dates and costs, review count, options (colour, size) and variants with their prices, specifications, description and category path. A coupon that the purchase earns for a later one is only in badges. shipping_price is null when the cost depends on the size of the order, as the delivery lines then say. The page shows no average rating and no review text: Search Carrefour Romania products gives the rating. A product no longer sold has no price, and availability says so. An unknown product fails with cause "not_found". Texts are in Romanian.

### How do I automatically get Carrefour Romania product on carrefour.ro?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/get-product

### Is there a carrefour.ro API to get Carrefour Romania product?

You do not need one. "Get Carrefour Romania product" drives the real carrefour.ro pages in a browser, so it works whether or not carrefour.ro offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, price, badges, coupon, images, rating, deposit, details, options, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, price_note, unit_price, description, availability, review_count, loyalty_price, discount_label, shipping_price, specifications, delivery_options, price_with_deposit.

### Do I need to be logged in to carrefour.ro?

No. It only uses pages of carrefour.ro that are reachable without signing in.

### Does it change anything on carrefour.ro, or only read data?

It only reads. It looks things up on carrefour.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.ro/get-product
