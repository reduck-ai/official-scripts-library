# Get a Bertrand product

Automatically get a Bertrand product on bertrand.pt. Read one product of Bertrand (bertrand.pt), Portugal's bookshop, from its URL or its id: title, authors, publisher, ISBN, publication date, pages, language, format and the other formats on sale (book, eBook, audiobook), price in euros and price before a discount, discount label, loyalty-card offer, stock line, delivery date line, shipping line and price, pictures, rating and review count, categories and description. Throws a not_found error when the product does not exist. Prices and delivery are those of Portugal: the site has no place picker.

- Site: bertrand.pt
- Address: `reduck/bertrand.pt/get-product`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bertrand.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products returns it. Used when url is not given.
- `url` (string, optional): The product's page on bertrand.pt, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `isbn` (string | null, optional)
- `pages` (integer | null, optional)
- `price` (number | null, optional)
- `coupon` (null, optional): Null: the page shows no voucher, code or box to tick that lowers the price. The loyalty card's credit is in card_offer.
- `format` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `authors` (array, optional)
- `formats` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `language` (string | null, optional)
- `ships_to` (string | null, optional): Null: the page names no place; its delivery is for Portugal.
- `condition` (string | null, optional): Null: the page states no condition.
- `publisher` (string | null, optional)
- `card_offer` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `date_published` (string | null, optional)
- `discount_label` (string | null, optional)
- `shipping_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get a Bertrand product" do?

Read one product of Bertrand (bertrand.pt), Portugal's bookshop, from its URL or its id: title, authors, publisher, ISBN, publication date, pages, language, format and the other formats on sale (book, eBook, audiobook), price in euros and price before a discount, discount label, loyalty-card offer, stock line, delivery date line, shipping line and price, pictures, rating and review count, categories and description. Throws a not_found error when the product does not exist. Prices and delivery are those of Portugal: the site has no place picker.

### How do I automatically get a Bertrand product on bertrand.pt?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/get-product

### Is there a bertrand.pt API to get a Bertrand product?

You do not need one. "Get a Bertrand product" drives the real bertrand.pt pages in a browser, so it works whether or not bertrand.pt offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, isbn, name, pages, price, coupon, format, images, rating, authors, formats, currency, delivery, language, ships_to, condition, publisher, card_offer, categories, list_price, price_text, description, availability, review_count, date_published, discount_label, shipping_label, shipping_price, list_price_text.

### Do I need to be logged in to bertrand.pt?

No. It only uses pages of bertrand.pt that are reachable without signing in.

### Does it change anything on bertrand.pt, or only read data?

It only reads. It looks things up on bertrand.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bertrand.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bertrand.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bertrand.pt/get-product
