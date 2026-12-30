# Get bücher.de product

Automatically get bücher.de product on buecher.de. Read one product of the German store bücher.de from its product id or its page link: name, subtitle, authors, maker, series, price and struck-through earlier price in euros, the voucher the page offers, stock line, home delivery and its cost, condition, rating with its breakdown, the customer reviews on the page, pictures, description, details table (publisher, pages, release date and more), and the other formats, conditions and editions of the title with their product ids. An id that the store does not know fails with a message that says so.

- Site: buecher.de
- Address: `reduck/buecher.de/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buecher.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buecher.de/get-product
```

## Input

- `product` (string, required): A product id (for example A1074644331, the product_id of Search bücher.de products) or a buecher.de product page link.

## Output

- `url` (string, required)
- `gtin` (string | null, required)
- `isbn` (string | null, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon.
- `badges` (array, required)
- `coupon` (string | null, required): The offer that lowers the price of this product, in the words of the page: what it saves, the code to type, its conditions. Null when there is none.
- `format` (string | null, required): The selected format, for example Hardcover or eBook. Null when the page offers no choice of format.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `series` (string | null, required)
- `authors` (array, required)
- `details` (array, required): The details table of the page, in German.
- `reviews` (array, required): The customer reviews the page shows, up to about five.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line with its cost, for example Sofort lieferbar, Versandkostenfrei (free delivery). Null for a product that cannot be delivered.
- `ships_to` (null, required): Always null: the page names no delivery place.
- `subtitle` (string | null, required)
- `variants` (array, required): The other formats, conditions and editions the page offers, each with its product id.
- `condition` (string | null, required): The selected condition, for example Neu or Gebraucht, gut (used, good). Null when the page names none.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price beside the price. Null when there is none.
- `product_id` (string, required)
- `promotions` (array, required): The offers in the banner of the page. One can be for other products of the store: coupon holds those for this product.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line, for example Sofort lieferbar, Erscheint am 12.1.2027 or Aktuell nicht bestellbar.
- `manufacturer` (string | null, required): The maker named above a product that is not a book.
- `review_count` (integer | null, required)
- `discount_label` (string | null, required): For example 22% sparen.
- `shipping_price` (number | null, required): 0 when home delivery is free. Null when the page only says that delivery costs are added, without an amount, for a download, and for a used book, where delivery says if it is free.
- `can_add_to_cart` (boolean, required)
- `list_price_label` (string | null, required): What the struck-through price is, for example UVP (the maker's recommended price).
- `rating_breakdown` (array, required): The number of reviews per number of stars. Empty when no one rated it.
- `condition_description` (string | null, required): What the page says of the state of a used book.

## FAQ

### What does "Get bücher.de product" do?

Read one product of the German store bücher.de from its product id or its page link: name, subtitle, authors, maker, series, price and struck-through earlier price in euros, the voucher the page offers, stock line, home delivery and its cost, condition, rating with its breakdown, the customer reviews on the page, pictures, description, details table (publisher, pages, release date and more), and the other formats, conditions and editions of the title with their product ids. An id that the store does not know fails with a message that says so.

### How do I automatically get bücher.de product on buecher.de?

Ask an AI agent connected to Reduck to run reduck/buecher.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/get-product

### Is there a buecher.de API to get bücher.de product?

You do not need one. "Get bücher.de product" drives the real buecher.de pages in a browser, so it works whether or not buecher.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, gtin, isbn, name, price, badges, coupon, format, images, rating, series, authors, details, reviews, currency, delivery, ships_to, subtitle, variants, condition, breadcrumb, list_price, product_id, promotions, description, availability, manufacturer, review_count, discount_label, shipping_price, can_add_to_cart, list_price_label, rating_breakdown, condition_description.

### Do I need to be logged in to buecher.de?

No. It only uses pages of buecher.de that are reachable without signing in.

### Does it change anything on buecher.de, or only read data?

It only reads. It looks things up on buecher.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buecher.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buecher.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buecher.de/get-product
