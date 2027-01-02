# Get Blackwell's product

Automatically get Blackwell's product on blackwells.co.uk. Get one book or item of Blackwell's (blackwells.co.uk), the UK bookshop, from its link or its ISBN. Returns its name, authors, edition, format, publication date, price, recommended retail price struck through (RRP), saving, currency, pictures, copies in stock and dispatch time, delivery line, the shops that have it to reserve and collect, its other formats and editions with their prices, description, bookseller notes, book information (publisher, language, pages, dimensions) and category path. A book the shop cannot sell has a null price, and availability says why. Blackwell's shows no ratings and no reviews, so these fields are null. The site sets the delivery country and the currency from where the browser is, and its price includes delivery there; ships_to names that place. A wrong or removed product is refused with an error.

- Site: blackwells.co.uk
- Address: `reduck/blackwells.co.uk/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackwells.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/get-product
```

## Input

- `url` (string, required): The product's link (https://blackwells.co.uk/bookshop/product/…), or its id: an ISBN, or the shop's own number, as Search Blackwell's products gives it.

## Output

- `id` (string, required): ISBN-13, or the shop's own number for a signed or a rare book.
- `url` (string, required)
- `name` (string, required): With its subtitle and its series, as the page writes it.
- `price` (number | null, optional): The price to pay, delivery to the place of ships_to included. Null when the book is not for sale.
- `author` (string | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): Null: the page shows none.
- `format` (string | null, optional)
- `images` (array, optional): The pictures of the gallery, cover first, then inside pages when the page shows some.
- `pickup` (string | null, optional): The line on reserving in a shop. Null when the page offers none.
- `rating` (number | null, optional): Null: the shop has no ratings.
- `stores` (array, optional): The shops of the page's stock list. Empty when it has none.
- `authors` (array, optional): Each person with their role when the page gives it, for example "Jim Kay (illustrator)".
- `details` (array, optional): The book information table.
- `edition` (string | null, optional): For example "Reprint" or "Signed by the author".
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `editions` (array, optional): Other formats and editions. Empty when the page lists none.
- `ships_to` (string | null, optional): The site's delivery line, which names the place, for example "Includes delivery to the UK".
- `subtitle` (string | null, optional)
- `condition` (string | null, optional): Null: the page states none. The description of a rare book says its state.
- `published` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The recommended retail price (RRP) that the page strikes through. Null when it strikes none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `sale_status` (string | null, optional): "Not available for sale" when the shop cannot sell it. Null otherwise.
- `availability` (string | null, optional): The stock line, for example "10+ copies available online - Usually dispatched within 72 hours" or "Out of stock", else "Not available for sale", else the delivery line.
- `button_label` (string | null, optional): The words of the buy button: "Add to basket" or "Pre-order". Null when it cannot be bought.
- `review_count` (integer | null, optional): Null: the shop has no reviews.
- `delivery_notes` (array, optional): The other delivery lines, for example "Includes customs fees."
- `discount_label` (string | null, optional): For example "Save £1.64".
- `shipping_price` (number | null, optional): 0 when the page says that the price includes delivery.
- `bookseller_notes` (string | null, optional)
- `list_price_label` (string | null, optional)
- `publication_details` (string | null, optional): Of a rare book.

## FAQ

### What does "Get Blackwell's product" do?

Get one book or item of Blackwell's (blackwells.co.uk), the UK bookshop, from its link or its ISBN. Returns its name, authors, edition, format, publication date, price, recommended retail price struck through (RRP), saving, currency, pictures, copies in stock and dispatch time, delivery line, the shops that have it to reserve and collect, its other formats and editions with their prices, description, bookseller notes, book information (publisher, language, pages, dimensions) and category path. A book the shop cannot sell has a null price, and availability says why. Blackwell's shows no ratings and no reviews, so these fields are null. The site sets the delivery country and the currency from where the browser is, and its price includes delivery there; ships_to names that place. A wrong or removed product is refused with an error.

### How do I automatically get Blackwell's product on blackwells.co.uk?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/get-product

### Is there a blackwells.co.uk API to get Blackwell's product?

You do not need one. "Get Blackwell's product" drives the real blackwells.co.uk pages in a browser, so it works whether or not blackwells.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, author, badges, coupon, format, images, pickup, rating, stores, authors, details, edition, currency, delivery, editions, ships_to, subtitle, condition, published, breadcrumb, list_price, price_text, description, sale_status, availability, button_label, review_count, delivery_notes, discount_label, shipping_price, bookseller_notes, list_price_label, publication_details.

### Do I need to be logged in to blackwells.co.uk?

No. It only uses pages of blackwells.co.uk that are reachable without signing in.

### Does it change anything on blackwells.co.uk, or only read data?

It only reads. It looks things up on blackwells.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackwells.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackwells.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackwells.co.uk/get-product
