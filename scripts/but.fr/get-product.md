# Get BUT.fr product

Automatically get BUT.fr product on but.fr. Get the details of a BUT.fr product: price, discount, rating, seller and delivery.

- Site: but.fr
- Address: `reduck/but.fr/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Give it the product id or link from the search script. You get the title, brand, EAN, price in euros with the old price and discount, rating, description, images and stock. You also see if you can buy it online and the fastest home delivery with its cost. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/but.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/but.fr/get-product
```

## Input

- `product` (string, required): Link of a BUT.fr product page or its product id (4894223246194), as Search BUT products gives it.
- `country` (string, optional): Code of the country to deliver to: FR (default), BE, CH, DE, ES, IT, LI, LU or NL. Another country than FR needs zipCode too, as on the site.
- `zipCode` (string, optional): Postcode to deliver to: a French one (69003), or one of the country given in country. When several towns share it, the first one BUT.fr lists is used.

## Output

- `id` (string, required)
- `ean` (string | null, required)
- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price in euros, taxes included, that a shopper who is not signed in pays, without the coupon.
- `badges` (array, required): Every promotion label above the product's name, in the site's words, those of coupon included. 15€ offerts* is a voucher for a later order: it takes nothing off this one.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words: a code to type (-20% code EXCLUWEB), a refund to claim after the purchase (Mon avantage BUT : 30€ remboursés*), an offer on products bought together (DUO MATELAS + SOMMIER : -10%*), or the private sale for a shopper signed in to a BUT account. Several are separated by a semicolon. An asterisk is the site's mark for terms it gives elsewhere. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null when nobody rated it.
- `seller` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line of the page, in its words, with its date and cost. Null when the page shows none.
- `ships_to` (string | null, required): The place BUT.fr names for delivery, as its page writes it (69003 LYON, BE - 1000 Bruxelles). Null when no zipCode is given: the page then names none.
- `condition` (string | null, required): Null: a BUT.fr product page states no condition for a new offer.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through price in euros. Null when the page shows none.
- `description` (string | null, required)
- `availability` (object, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery adds to price, in euros, as the page shows it: the lowest cost of the delivery options of BUT, or the cost of the first delivery option of a partner seller. 0 when the page says Offert.
- `discount_percent` (number | null, required)
- `private_sale_price` (number | null, required): The Ventes privees price the page shows, in euros: only a shopper signed in to a BUT account pays it. Null when the page shows none.
- `private_discount_percent` (number | null, required)

## FAQ

### What does "Get BUT.fr product" do?

Fetch one BUT.fr product page by its product id or link (the id that Search BUT products returns, for example 4894223246194). Returns name, brand, EAN, price and struck-through list price in euros with the discount, coupon (a code, a refund to claim, a private sale for signed-in shoppers: what to do to pay less than the price), promotion badges, rating and review count, the seller, a short description, the images, the breadcrumb, the availability, and the home delivery with its date, its cost and the place it ships to. Pass zipCode to get the delivery for a place, with country for one of the eight other countries BUT.fr lists; without it, the delivery is the general one for France. An unknown product or postcode fails with an error that says so.

### How do I automatically get BUT.fr product on but.fr?

Ask an AI agent connected to Reduck to run reduck/but.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/get-product

### Is there a but.fr API to get BUT.fr product?

You do not need one. "Get BUT.fr product" drives the real but.fr pages in a browser, so it works whether or not but.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, rating, seller, currency, delivery, ships_to, condition, breadcrumb, list_price, description, availability, review_count, shipping_price, discount_percent, private_sale_price, private_discount_percent.

### Do I need to be logged in to but.fr?

No. It only uses pages of but.fr that are reachable without signing in.

### Does it change anything on but.fr, or only read data?

It only reads. It looks things up on but.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/but.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/but.fr/get-product
