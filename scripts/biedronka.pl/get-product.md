# Get Biedronka product

Automatically get Biedronka product on biedronka.pl. Read one Biedronka product from its link or its number. A product of the online shop (home.biedronka.pl) gives its name, brand, price in złoty, coupon, promotions, the crossed-out price with the label that says what it is, the unit price, the promotion's dates and the regular price, badges, pictures, stock or delivery line, free delivery, sizes and other options, EAN, description, attributes and manufacturer. coupon is what the shopper must do to pay less than price, never taken off it, with its condition and end date: type a code once signed in, or buy several. promotions has every offer the page explains, also one that only lowers the price of another product. A link to one of this week's store offers (www.biedronka.pl/pl/product,id,…) gives its name, price, picture, description and the dates of the offer; sold says which of the two it is. Biedronka shows no ratings or reviews, and delivers in Poland at one price list, with no place to choose. A link that opens another product is refused.

- Site: biedronka.pl
- Address: `reduck/biedronka.pl/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biedronka.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/get-product
```

## Input

- `id` (string, optional): The number of a product of the online shop, as search-products returns it (for example 681706).
- `url` (string, optional): The link of the product's page, on home.biedronka.pl or www.biedronka.pl. Give either url or id.

## Output

- `id` (string, required)
- `ean` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `sold` (string, required): online: a product of the online shop. in_store: an offer of the stores, which the site does not sell online.
- `brand` (string | null, required)
- `price` (number | null, required)
- `badges` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words with its condition and end date: type a code in the basket once signed in, or buy several. price never includes it. Null when the page shows none, and when its offer only lowers the price of another product.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no ratings.
- `options` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The courier line, in the page's words.
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the page states no condition.
- `attributes` (array, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The crossed-out price; list_price_label says what it is. Null when the page shows none.
- `price_text` (string | null, required): The price as the page writes it, with its unit on a store offer.
- `promotions` (array, required): Every offer the page explains, the coupon's included, and those that lower the price of another product bought with this one.
- `description` (string | null, required)
- `price_label` (string | null, required): The label under the price of a store offer, for example SUPERCENA.
- `availability` (string | null, required): The stock line when the page shows one (unavailable, few pieces left), else the first delivery line. For a store offer, its dates.
- `manufacturer` (array, required)
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `price_details` (array, required): The lines under the price: unit price, dates of the promotion, regular price outside it.
- `discount_label` (string | null, required)
- `shipping_price` (number | null, required): 0 when the page has the free delivery badge. Null otherwise: delivery is then paid under 199 zł of basket.
- `delivery_details` (array, required): The other delivery lines: to a pickup point, the surcharge of a bulky product.
- `list_price_label` (string | null, required)
- `short_description` (string | null, required)

## FAQ

### What does "Get Biedronka product" do?

Read one Biedronka product from its link or its number. A product of the online shop (home.biedronka.pl) gives its name, brand, price in złoty, coupon, promotions, the crossed-out price with the label that says what it is, the unit price, the promotion's dates and the regular price, badges, pictures, stock or delivery line, free delivery, sizes and other options, EAN, description, attributes and manufacturer. coupon is what the shopper must do to pay less than price, never taken off it, with its condition and end date: type a code once signed in, or buy several. promotions has every offer the page explains, also one that only lowers the price of another product. A link to one of this week's store offers (www.biedronka.pl/pl/product,id,…) gives its name, price, picture, description and the dates of the offer; sold says which of the two it is. Biedronka shows no ratings or reviews, and delivers in Poland at one price list, with no place to choose. A link that opens another product is refused.

### How do I automatically get Biedronka product on biedronka.pl?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/get-product

### Is there a biedronka.pl API to get Biedronka product?

You do not need one. "Get Biedronka product" drives the real biedronka.pl pages in a browser, so it works whether or not biedronka.pl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, sold, brand, price, badges, coupon, images, rating, options, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, price_text, promotions, description, price_label, availability, manufacturer, review_count, price_details, discount_label, shipping_price, delivery_details, list_price_label, short_description.

### Do I need to be logged in to biedronka.pl?

No. It only uses pages of biedronka.pl that are reachable without signing in.

### Does it change anything on biedronka.pl, or only read data?

It only reads. It looks things up on biedronka.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biedronka.pl/get-product
