# Get Decathlon Belgium product

Automatically get Decathlon Belgium product on decathlon.be. Fetch one Decathlon Belgium (decathlon.be) product page from its link (as returned by Search Decathlon Belgium products), optionally for a Belgian postcode. Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first in euros (the lowest one when sizes have different prices), the struck-through price before a discount, the small lines beside the price (promotion dates, price per unit, earlier price), the coupon (what to do to pay less, such as buying several, with its dates), the badges, every picture of that color, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.be product page, or a postcode the picker does not know, fails with an error that says so. Texts are in French.

- Site: decathlon.be
- Address: `reduck/decathlon.be/get-product`
- Updated: 2026-12-28 (v9)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.be/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.be/fr/p/...), as returned by Search Decathlon Belgium products.
- `zipCode` (string, optional): A Belgian postcode (4 digits, such as 1000 for Brussels; the picker also knows Luxembourg's) to read the delivery lines for, as the page's postcode picker sets it. Without it, the page's delivery lines are for no postcode and ships_to is null.

## Output

- `url` (string, required): The product page link, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first for the color the link opens, in euros, without the coupon. When sizes have different prices, the page shows the lowest one, with price_prefix (the price of each size is in variants). Null when the page shows no price.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: type a code, buy several (50% sur la 3ème paire) or buy a larger quantity (the price of each quantity). Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names (1000), as the page writes it: every field is as the page shows it for that place. Null when the page names none (no zipCode given): its delivery is then one promise for Belgium.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): Decathlon's code for the condition of the offer of price when it is not new (for example SECOND_HAND_LIKE_NEW). Null for a new product, as the page then shows none.
- `list_price` (number | null, required): The price before a discount that the page strikes through beside price, in euros. Null when it strikes none: an earlier price it only writes (Avant 9,00 €) is in price_notes.
- `availability` (string | null, required): The first delivery or pickup line of an option the shopper can get, mode and status as written, else the first line shown. Null when the page shows none.
- `shipping_price` (number | null, required): Always null: the page shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): Every sticker above the name, as written (Fin de série, Prix en baisse), the coupon included.
- `rating` (number | null, optional)
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's Comment l'obtenir block, in its order.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines beside and under the price, as written: the dates of the promotion, the price per unit, an earlier price (Avant 9,00 €).
- `other_colors` (array, optional)
- `price_prefix` (string | null, optional): The word the page writes before price when it depends on the size (Dès: from). Null when it writes none.
- `review_count` (integer | null, optional)
- `item_group_id` (string | null, optional)

## FAQ

### What does "Get Decathlon Belgium product" do?

Fetch one Decathlon Belgium (decathlon.be) product page from its link (as returned by Search Decathlon Belgium products), optionally for a Belgian postcode. Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first in euros (the lowest one when sizes have different prices), the struck-through price before a discount, the small lines beside the price (promotion dates, price per unit, earlier price), the coupon (what to do to pay less, such as buying several, with its dates), the badges, every picture of that color, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.be product page, or a postcode the picker does not know, fails with an error that says so. Texts are in French.

### How do I automatically get Decathlon Belgium product on decathlon.be?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/get-product

### Is there a decathlon.be API to get Decathlon Belgium product?

You do not need one. "Get Decathlon Belgium product" drives the real decathlon.be pages in a browser, so it works whether or not decathlon.be offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, price_prefix, review_count, item_group_id, shipping_price.

### Do I need to be logged in to decathlon.be?

No. It only uses pages of decathlon.be that are reachable without signing in.

### Does it change anything on decathlon.be, or only read data?

It only reads. It looks things up on decathlon.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.be/get-product
