# Get Bookzone.ro product

Automatically get Bookzone.ro product on bookzone.ro. Read one product of bookzone.ro, the Romanian online bookshop, from its link, as Search Bookzone.ro products returns it: name, subtitle, authors, publisher, ISBN, price in lei and the producer's recommended price (PRP) with the discount badge, the coupon that lowers the price today (such as the extra discount of the shop's pop-up), pictures, stock or delivery line, home delivery and Easybox locker lines, stock in Bookzone's own bookshops, rating with its breakdown and all the reviews the page holds, Goodreads rating, the lowest price of the book inside a package, the books of a package, specifications, categories and description. The page gives one delivery promise for Romania, which ships_to names; it shows no delivery price except on a product with free delivery, so shipping_price is otherwise null. A product that does not exist fails with a not_found error, and a link that opens something else is refused. Texts are in Romanian.

- Site: bookzone.ro
- Address: `reduck/bookzone.ro/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bookzone.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/get-product
```

## Input

- `url` (string, required): The product's link on bookzone.ro, for example https://bookzone.ro/carte/ce-stie-doar-vantul.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than the price, and what it saves, in the page's words: the discount of the shop's pop-up while it runs, a first order discount, a lower price as a second book. Several are separated by |. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page's stock line (Produs indisponibil, or the date of a pre-order), else its first delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says Transport gratuit for this product, else null: free delivery from a minimum basket is a condition.
- `isbn` (string | null, optional): Null for a package, whose page shows none.
- `badges` (array, optional)
- `authors` (array, optional)
- `reviews` (array, optional)
- `subtitle` (string | null, optional)
- `promotion` (string | null, optional)
- `publisher` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The producer's recommended price, when the page shows it above the price.
- `description` (string | null, optional)
- `store_stock` (array, optional)
- `goodreads_url` (string | null, optional)
- `discount_label` (string | null, optional)
- `specifications` (array, optional)
- `locker_delivery` (string | null, optional)
- `goodreads_rating` (number | null, optional)
- `package_products` (array, optional)
- `price_in_package` (number | null, optional): The lowest price of this book when bought inside a package, as the page shows it.
- `rating_breakdown` (object | null, optional)
- `second_book_price` (number | null, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Bookzone.ro product" do?

Read one product of bookzone.ro, the Romanian online bookshop, from its link, as Search Bookzone.ro products returns it: name, subtitle, authors, publisher, ISBN, price in lei and the producer's recommended price (PRP) with the discount badge, the coupon that lowers the price today (such as the extra discount of the shop's pop-up), pictures, stock or delivery line, home delivery and Easybox locker lines, stock in Bookzone's own bookshops, rating with its breakdown and all the reviews the page holds, Goodreads rating, the lowest price of the book inside a package, the books of a package, specifications, categories and description. The page gives one delivery promise for Romania, which ships_to names; it shows no delivery price except on a product with free delivery, so shipping_price is otherwise null. A product that does not exist fails with a not_found error, and a link that opens something else is refused. Texts are in Romanian.

### How do I automatically get Bookzone.ro product on bookzone.ro?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/get-product

### Is there a bookzone.ro API to get Bookzone.ro product?

You do not need one. "Get Bookzone.ro product" drives the real bookzone.ro pages in a browser, so it works whether or not bookzone.ro offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, isbn, name, price, badges, coupon, images, rating, authors, reviews, currency, delivery, ships_to, subtitle, condition, promotion, publisher, categories, list_price, description, store_stock, availability, review_count, goodreads_url, discount_label, shipping_price, specifications, locker_delivery, goodreads_rating, package_products, price_in_package, rating_breakdown, second_book_price, short_description.

### Do I need to be logged in to bookzone.ro?

No. It only uses pages of bookzone.ro that are reachable without signing in.

### Does it change anything on bookzone.ro, or only read data?

It only reads. It looks things up on bookzone.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bookzone.ro/get-product
