# Get Buscalibre Argentina book

Automatically get Buscalibre Argentina book on buscalibre.com.ar. Fetch one product page of buscalibre.com.ar (Argentina) by its URL or its id. Returns name, authors, publisher, price in Argentine pesos, list_price, coupon (a promotion the shopper must act on, such as "Promoción 3x2"), discount, images, availability (the stock line), condition, delivery (the arrival line, with its dates and place), ships_to, origin, rating, review_count, the book's attributes (year, language, pages, binding, ISBN, categories), description, author biography and every review on the page. offers lists each option the page sells, for example a new copy and an imported used one, each with its own price, condition and delivery; price is the option the page selects. A sold-out book has no price and no offers, and availability says so. The site shows no delivery cost before the checkout, so shipping_price is null. A link that leads to another product is refused.

- Site: buscalibre.com.ar
- Address: `reduck/buscalibre.com.ar/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/get-product
```

## Input

- `id` (string, optional): The product's id: the number at the end of its page's address. Give this or url.
- `url` (string, optional): The product's page on buscalibre.com.ar, as Search Buscalibre Argentina books returns it. Give this or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional): The price of the option the page selects, without the coupon. Null when the book is sold out.
- `coupon` (string | null, optional): The promotion the shopper must act on to pay less than price, in the site's words: "Promoción 3x2" (take three, pay two). Null when the page shows none.
- `images` (array, optional)
- `offers` (array, optional)
- `origin` (string | null, optional): Where the copy comes from: "Origen: Argentina", "Importado".
- `rating` (number | null, optional): Average out of 5. Null when nobody rated it.
- `authors` (array, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional): The place the page's header names for delivery.
- `condition` (string | null, optional): "Libro Nuevo", "Libro Usado (Buen Estado)".
- `publisher` (string | null, optional)
- `attributes` (object, optional): The rows of the book's data sheet, by their label.
- `author_bio` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line, in the page's words: "Quedan 5 unidades", "Última Unidad", "Sin Stock".
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the site shows no delivery cost before the checkout.

## FAQ

### What does "Get Buscalibre Argentina book" do?

Fetch one product page of buscalibre.com.ar (Argentina) by its URL or its id. Returns name, authors, publisher, price in Argentine pesos, list_price, coupon (a promotion the shopper must act on, such as "Promoción 3x2"), discount, images, availability (the stock line), condition, delivery (the arrival line, with its dates and place), ships_to, origin, rating, review_count, the book's attributes (year, language, pages, binding, ISBN, categories), description, author biography and every review on the page. offers lists each option the page sells, for example a new copy and an imported used one, each with its own price, condition and delivery; price is the option the page selects. A sold-out book has no price and no offers, and availability says so. The site shows no delivery cost before the checkout, so shipping_price is null. A link that leads to another product is refused.

### How do I automatically get Buscalibre Argentina book on buscalibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/get-product

### Is there a buscalibre.com.ar API to get Buscalibre Argentina book?

You do not need one. "Get Buscalibre Argentina book" drives the real buscalibre.com.ar pages in a browser, so it works whether or not buscalibre.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, coupon, images, offers, origin, rating, authors, reviews, currency, delivery, discount, ships_to, condition, publisher, attributes, author_bio, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to buscalibre.com.ar?

No. It only uses pages of buscalibre.com.ar that are reachable without signing in.

### Does it change anything on buscalibre.com.ar, or only read data?

It only reads. It looks things up on buscalibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.com.ar/get-product
