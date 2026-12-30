# Get bkmkitap.com product

Automatically get bkmkitap.com product on bkmkitap.com. Fetch one product page of bkmkitap.com, a Turkish shop of books, stationery and toys, by its link. Returns name, price in Turkish lira, price before the discount, discount and savings, loyalty points, pictures, author, publisher or brand, breadcrumb, book details (type, cover, pages, ISBN, year, paper), description, units sold, rating, number of reviews, ratings per star and the 10 reviews of the page. availability is "Tükendi" for a product that is sold out, and null otherwise, as the shop shows no stock line for a product it can sell. The shop has no delivery place to choose, and its product pages show no delivery line or price and no condition: these fields are null. A link to a page that does not exist, or that is not a product, is refused.

- Site: bkmkitap.com
- Address: `reduck/bkmkitap.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bkmkitap.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/get-product
```

## Input

- `url` (string, required): Link of the product's page, as Search bkmkitap.com products gives it, for example https://www.bkmkitap.com/masumiyet-muzesi.

## Output

- `id` (string, required): The shop's number for the product.
- `url` (string, required): The page the product was read from.
- `code` (string | null, required): The ISBN of a book, or the barcode of another product.
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required)
- `author` (string | null, required): The author of a book, or the line of a product that is not a book.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page writes it. Null when nobody rated it.
- `reviews` (array | null, required): The reviews on the page, newest first, 10 at most. Null when they did not load.
- `savings` (number | null, required): What the page says the discount saves.
- `currency` (string | null, required): ISO 4217 code of every price. Null when price is null.
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the shop states no condition.
- `attributes` (object, required): The details under the price, by their label on the page.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price. Null when the product is not reduced.
- `units_sold` (string | null, required): The sales line, for example "48670 adet satılmıştır."
- `description` (string | null, required)
- `availability` (string | null, required): "Tükendi" (sold out) as the page shows it. Null for a product on sale, whose page shows no stock line.
- `review_count` (integer | null, required): Null when there are none, or when the reviews did not load (see reviews_error).
- `reviews_error` (string | null, required): Why the reviews did not load. Null when they did.
- `loyalty_points` (number | null, required): The Parapuan the purchase earns.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `discount_percent` (number | null, required)
- `list_price_label` (string | null, required): What the page calls the list price, for example "Üretici Liste Fiyatı".
- `rating_breakdown` (object | null, required): Number of ratings per star. Null when nobody rated it.

## FAQ

### What does "Get bkmkitap.com product" do?

Fetch one product page of bkmkitap.com, a Turkish shop of books, stationery and toys, by its link. Returns name, price in Turkish lira, price before the discount, discount and savings, loyalty points, pictures, author, publisher or brand, breadcrumb, book details (type, cover, pages, ISBN, year, paper), description, units sold, rating, number of reviews, ratings per star and the 10 reviews of the page. availability is "Tükendi" for a product that is sold out, and null otherwise, as the shop shows no stock line for a product it can sell. The shop has no delivery place to choose, and its product pages show no delivery line or price and no condition: these fields are null. A link to a page that does not exist, or that is not a product, is refused.

### How do I automatically get bkmkitap.com product on bkmkitap.com?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/get-product

### Is there a bkmkitap.com API to get bkmkitap.com product?

You do not need one. "Get bkmkitap.com product" drives the real bkmkitap.com pages in a browser, so it works whether or not bkmkitap.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, code, name, brand, price, author, coupon, images, rating, reviews, savings, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, units_sold, description, availability, review_count, reviews_error, loyalty_points, shipping_price, discount_percent, list_price_label, rating_breakdown.

### Do I need to be logged in to bkmkitap.com?

No. It only uses pages of bkmkitap.com that are reachable without signing in.

### Does it change anything on bkmkitap.com, or only read data?

It only reads. It looks things up on bkmkitap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bkmkitap.com/get-product
