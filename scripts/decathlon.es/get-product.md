# Get Decathlon Spain product

Automatically get Decathlon Spain product on decathlon.es. Fetch one Decathlon Spain (decathlon.es) product page from its link (as returned by Search Decathlon Spain products), optionally for a Spanish postcode. Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first (that of the first size) and the struck-through price before a discount in euros, the coupon (what to do to pay less: a Decathlon membership, a promo code or several units), the badges, every picture of that color, the stock, delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.es product page, or a postcode the site does not know, fails with an error that says so. The site takes only Spanish postcodes. Texts are in Spanish.

- Site: decathlon.es
- Address: `reduck/decathlon.es/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.es/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.es/es/p/...), as returned by Search Decathlon Spain products.
- `zipCode` (string, optional): A Spanish postcode, for example "41001": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The product page link, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first, in euros, without the coupon: that of the first size of the color the link opens (the price of each size is in variants). Null when no size has a price.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: be a Decathlon member in its app (Extra Member App -10%), type a code or buy several. Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it (41001), once one is set: every delivery and pickup line is then for that place. Null when none is set: the lines are then the page's for no postcode.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): Decathlon's code for the condition of the offer of price when it is not new (for example SECOND_HAND_LIKE_NEW). Null for a new product, as the page then shows none.
- `availability` (string | null, required): The stock sticker of the page (Últimas unidades), else the first delivery or pickup line of an option the shopper can get, mode and status as written, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page shows no delivery price, with or without a postcode.
- `rrp` (number | null, optional): The PVPR the page writes under the price of that same size, in euros. Null when it shows none.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): Every sticker above the name, as written (Primer precio técnico, Últimas unidades, Extra Member App -10%), the coupon included.
- `seller` (string | null, optional): The seller of the offer of price (Decathlon or a marketplace seller).
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order.
- `list_price` (number | null, optional): The struck-through price before a discount of that same size, in euros. Null when the page shows none.
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)

## FAQ

### What does "Get Decathlon Spain product" do?

Fetch one Decathlon Spain (decathlon.es) product page from its link (as returned by Search Decathlon Spain products), optionally for a Spanish postcode. Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first (that of the first size) and the struck-through price before a discount in euros, the coupon (what to do to pay less: a Decathlon membership, a promo code or several units), the badges, every picture of that color, the stock, delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.es product page, or a postcode the site does not know, fails with an error that says so. The site takes only Spanish postcodes. Texts are in Spanish.

### How do I automatically get Decathlon Spain product on decathlon.es?

Ask an AI agent connected to Reduck to run reduck/decathlon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.es/get-product

### Is there a decathlon.es API to get Decathlon Spain product?

You do not need one. "Get Decathlon Spain product" drives the real decathlon.es pages in a browser, so it works whether or not decathlon.es offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns rrp, url, name, brand, color, price, badges, coupon, images, rating, seller, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, availability, other_colors, review_count, item_group_id, shipping_price.

### Do I need to be logged in to decathlon.es?

No. It only uses pages of decathlon.es that are reachable without signing in.

### Does it change anything on decathlon.es, or only read data?

It only reads. It looks things up on decathlon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.es/get-product
