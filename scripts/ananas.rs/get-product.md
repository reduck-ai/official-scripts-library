# Get ananas.rs product

Automatically get ananas.rs product on ananas.rs. Get one product of ananas.rs, Serbia's online marketplace, from its URL or its id: name, brand, seller, price in dinars, coupon (a voucher code or a Super Kombo offer, with what it saves), price before a discount with its dates, lowest price of the last 30 days, pictures, stock line, delivery line with its dates and cost, delivery price per method, options (colour, size…) with the id and URL of each variant, specifications, description, badges, rating, the reviews its page shows (up to 10), and what other sellers ask for the same product. Each id is one seller's offer of one variant. A product that does not exist fails with the cause not_found. The site names no delivery place, so ships_to is null.

- Site: ananas.rs
- Address: `reduck/ananas.rs/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ananas.rs/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ananas.rs/get-product
```

## Input

- `id` (string, optional): The product's id: the number at the end of its URL. Give url or id.
- `url` (string, optional): The product's URL, as Search ananas.rs products gives it. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What to do to pay less than the price, and what it saves, in the site's words: a code to type ("-3.000 RSD uz kod DYSON3000 - Unesi kod…"), or several products to buy together (Super Kombo). Several are separated by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the site names no delivery place.
- `condition` (string | null, required): The page's specification row that says the product is refurbished. Null when the page states no condition.
- `availability` (string | null, required): The stock line when the product is sold out, else the first delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the delivery to an address. 0 when free.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The labels the page shows under the price, for example "Ananas As" or a gift.
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional): The reviews the page shows, up to 10.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount. Null when there is none.
- `description` (string | null, optional)
- `other_offers` (array, optional): What other sellers ask for the same product.
- `rating_counts` (object | null, optional): How many ratings gave each number of stars, from "5" to "1".
- `discount_label` (string | null, optional)
- `specifications` (object, optional)
- `delivery_methods` (array, optional)
- `discount_ends_at` (string | null, optional): Local time in Serbia.
- `available_quantity` (integer | null, optional): How many the site lets a shopper order now.
- `discount_starts_at` (string | null, optional): Local time in Serbia.
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get ananas.rs product" do?

Get one product of ananas.rs, Serbia's online marketplace, from its URL or its id: name, brand, seller, price in dinars, coupon (a voucher code or a Super Kombo offer, with what it saves), price before a discount with its dates, lowest price of the last 30 days, pictures, stock line, delivery line with its dates and cost, delivery price per method, options (colour, size…) with the id and URL of each variant, specifications, description, badges, rating, the reviews its page shows (up to 10), and what other sellers ask for the same product. Each id is one seller's offer of one variant. A product that does not exist fails with the cause not_found. The site names no delivery place, so ships_to is null.

### How do I automatically get ananas.rs product on ananas.rs?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/get-product

### Is there a ananas.rs API to get ananas.rs product?

You do not need one. "Get ananas.rs product" drives the real ananas.rs pages in a browser, so it works whether or not ananas.rs offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, rating, seller, options, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, description, availability, other_offers, review_count, rating_counts, discount_label, shipping_price, specifications, delivery_methods, discount_ends_at, available_quantity, discount_starts_at, lowest_price_30_days.

### Do I need to be logged in to ananas.rs?

No. It only uses pages of ananas.rs that are reachable without signing in.

### Does it change anything on ananas.rs, or only read data?

It only reads. It looks things up on ananas.rs and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ananas.rs/get-product
