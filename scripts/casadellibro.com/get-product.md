# Get a Casa del Libro product

Automatically get a Casa del Libro product on casadellibro.com. Read one product page of casadellibro.com (Spain) from its URL: name, authors, publisher, ISBN, format, pages, publication date, price and the price before the discount in euros, the seller and condition when only other sellers offer it, delivery and pickup lines, availability, badges, pictures, rating out of 5 with its review count, and the other formats of the same book (hardcover, paperback, pocket, ebook) with their prices and URLs. An old or alternative URL that the site redirects to the product's own page returns that page and its id. A URL of a product that does not exist fails with a not_found error. The site has no delivery place picker: prices and delivery are those of Spain.

- Site: casadellibro.com
- Address: `reduck/casadellibro.com/get-product`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casadellibro.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/get-product
```

## Input

- `url` (string, required): The product page, as search-products returns it, e.g. https://www.casadellibro.com/libro-1984/9788441440678/13272635.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in euros. Null when the page shows none.
- `coupon` (string | null, required): What to do to pay less than price. Null: the product page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, in the page's words, e.g. "Recíbelo el martes 29 de diciembre."
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): The condition the page states for another seller's offer (NUEVO, BUENO…). Null for Casa del Libro's own offer.
- `availability` (string | null, required): The page's stock line ("¡Últimas unidades!", "Sólo disponible de otros vendedores"), else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds: another seller's shipping price, 0 when the page says delivery is free, else null (the site's free delivery depends on the basket).
- `isbn` (string | null, optional)
- `pages` (integer | null, optional)
- `badges` (array, optional): The labels the page shows on the product, e.g. Premiado, Preventa, ¡Últimas unidades!, and the discount as -5%.
- `format` (string | null, optional): The selected format, as its button names it (Tapa dura, Tapa blanda, eBook…). Null when the page shows no format buttons.
- `pickup` (string | null, optional): The pickup in a bookshop line, e.g. "O recógelo en librería gratis en 59 minutos."
- `seller` (string | null, optional): The seller of the offer of price: Casa del Libro, or another seller when only other sellers offer it.
- `authors` (array, optional)
- `formats` (array, optional): The other formats and editions of the same book that the page offers, with their prices.
- `subtitle` (string | null, optional)
- `promotion` (string | null, optional): The gift that comes with the product, in the page's words. Null when the page shows none.
- `publisher` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price before the discount. Null when none.
- `description` (string | null, optional)
- `bono_cultural` (string | null, optional): The page's line that says the product can be paid with the Bono Cultural. Null when the page shows none.
- `date_published` (string | null, optional)
- `other_sellers_from` (number | null, optional): The lowest price of other sellers (new and used), as the page's "Otros vendedores desde" link gives it, beside Casa del Libro's own price. Null when none.

## FAQ

### What does "Get a Casa del Libro product" do?

Read one product page of casadellibro.com (Spain) from its URL: name, authors, publisher, ISBN, format, pages, publication date, price and the price before the discount in euros, the seller and condition when only other sellers offer it, delivery and pickup lines, availability, badges, pictures, rating out of 5 with its review count, and the other formats of the same book (hardcover, paperback, pocket, ebook) with their prices and URLs. An old or alternative URL that the site redirects to the product's own page returns that page and its id. A URL of a product that does not exist fails with a not_found error. The site has no delivery place picker: prices and delivery are those of Spain.

### How do I automatically get a Casa del Libro product on casadellibro.com?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/get-product

### Is there a casadellibro.com API to get a Casa del Libro product?

You do not need one. "Get a Casa del Libro product" drives the real casadellibro.com pages in a browser, so it works whether or not casadellibro.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, isbn, name, pages, price, badges, coupon, format, images, pickup, rating, seller, authors, formats, currency, delivery, ships_to, subtitle, condition, promotion, publisher, list_price, description, availability, review_count, bono_cultural, date_published, shipping_price, other_sellers_from.

### Do I need to be logged in to casadellibro.com?

No. It only uses pages of casadellibro.com that are reachable without signing in.

### Does it change anything on casadellibro.com, or only read data?

It only reads. It looks things up on casadellibro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casadellibro.com/get-product
