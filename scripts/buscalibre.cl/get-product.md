# Get Buscalibre Chile product

Automatically get Buscalibre Chile product on buscalibre.cl. Read one product of Buscalibre Chile (buscalibre.cl), a bookshop, from its URL or its id, as Search Buscalibre Chile products returns them: name, author, publisher, ISBN, price and price before the discount in Chilean pesos, discount label, stock line (for example "Quedan 7 unidades" or "Sin Stock"), delivery line with its dates and the place it is for, condition, pictures, rating, review count, every review of the page, the description, the categories and the details table. offers lists every option the page sells, new or used, each with its price, origin and delivery time; the main fields describe the selected one. An out-of-stock product has a null price. The site shows no delivery price on the page. A product that does not exist is refused, and so is a link that leads to another product, which the error names.

- Site: buscalibre.cl
- Address: `reduck/buscalibre.cl/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.cl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/get-product
```

## Input

- `id` (string, optional): Buscalibre's product id, e.g. 52876294 (the id of a search result, the last number of the URL).
- `url` (string, optional): The product's page, e.g. https://www.buscalibre.cl/libro-harry-potter-y-el-caliz-de-fuego-harry-potter-4/9789878000213/p/52876294. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than the price, in the page's words. Null: Buscalibre's product pages show no coupon.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): For example "Libro Nuevo" or "Libro Usado (Buen Estado)". Null for an ebook or a product out of stock.
- `list_price` (number | null, required): The struck-through price. Null when none is shown.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `isbn` (string | null, optional)
- `author` (string | null, optional)
- `offers` (array, optional)
- `reviews` (array, optional)
- `discount` (string | null, optional)
- `publisher` (string | null, optional)
- `attributes` (object, optional)
- `categories` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Buscalibre Chile product" do?

Read one product of Buscalibre Chile (buscalibre.cl), a bookshop, from its URL or its id, as Search Buscalibre Chile products returns them: name, author, publisher, ISBN, price and price before the discount in Chilean pesos, discount label, stock line (for example "Quedan 7 unidades" or "Sin Stock"), delivery line with its dates and the place it is for, condition, pictures, rating, review count, every review of the page, the description, the categories and the details table. offers lists every option the page sells, new or used, each with its price, origin and delivery time; the main fields describe the selected one. An out-of-stock product has a null price. The site shows no delivery price on the page. A product that does not exist is refused, and so is a link that leads to another product, which the error names.

### How do I automatically get Buscalibre Chile product on buscalibre.cl?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/get-product

### Is there a buscalibre.cl API to get Buscalibre Chile product?

You do not need one. "Get Buscalibre Chile product" drives the real buscalibre.cl pages in a browser, so it works whether or not buscalibre.cl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, isbn, name, price, author, coupon, images, offers, rating, reviews, currency, delivery, discount, ships_to, condition, publisher, attributes, categories, list_price, price_text, description, availability, review_count, shipping_price.

### Do I need to be logged in to buscalibre.cl?

No. It only uses pages of buscalibre.cl that are reachable without signing in.

### Does it change anything on buscalibre.cl, or only read data?

It only reads. It looks things up on buscalibre.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.cl/get-product
