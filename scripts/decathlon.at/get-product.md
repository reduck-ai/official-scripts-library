# Get Decathlon Austria product

Automatically get Decathlon Austria product on decathlon.at. Fetch one Decathlon Austria (decathlon.at) product page from its link (as returned by Search Decathlon Austria products), optionally for an Austrian postcode. Returns the name, brand, description, rating, review count and the first reviews of the page, the color the link opens, the price the page shows and the struck-through price before a discount in euros, the coupon (what to do to pay less, such as buying several, with the total for each quantity and the dates of the offer), the notes under the price (promotion dates, lowest earlier price), every picture of that color, the badges, the seller and the condition, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller, the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.at product page, a product that is gone, or a postcode the site does not know, fails with an error that says so. The site takes Austrian postcodes only. Texts are in German.

- Site: decathlon.at
- Address: `reduck/decathlon.at/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.at/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.at/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.at/p/...), as returned by Search Decathlon Austria products.
- `zipCode` (string, optional): An Austrian postcode (Postleitzahl), for example "1010": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The product page the browser ended on, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first, in euros, without the coupon (the price of each size is in variants). Null when the page shows no price.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: buy several (Ab 3 Stk. günstiger ; 3 für € 22,47, the total for 3), combine several of a range (Kombiniere 3 für € 6,87) or type a code. Several parts are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it (1010), once one is set. Null when none is set: the lines are then the page's for no postcode.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): The condition the page shows as selected, as written, for a used or refurbished product. Null when the page shows none, as for a new product.
- `availability` (string | null, required): The out-of-stock words beside the price, else the first delivery or pickup line of an option the shopper can get, mode and status as written, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page says a delivery fee can apply and shows no amount. home_delivery_cost gives the one in the page's data.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): The badges above the name, as written, the coupon's included.
- `seller` (string | null, optional): The seller of the offer of price.
- `reviews` (array | null, optional): The few reviews the product page shows. Empty when it has none, null when they did not load in time.
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order.
- `list_price` (number | null, optional): The struck-through price before a discount, in euros. Null when the page shows none.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as written: promotion dates, taxes and delivery fee, lowest price of the last 30 days, price per kilo.
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `discount_label` (string | null, optional): The discount, as the page writes it (20 % Rabatt). Null when none is shown.
- `home_delivery_cost` (number | null, optional): The cost of home delivery for the offer of price, in euros, from the page's own data. The page does not show it, and it does not say if a larger basket gets free delivery.

## FAQ

### What does "Get Decathlon Austria product" do?

Fetch one Decathlon Austria (decathlon.at) product page from its link (as returned by Search Decathlon Austria products), optionally for an Austrian postcode. Returns the name, brand, description, rating, review count and the first reviews of the page, the color the link opens, the price the page shows and the struck-through price before a discount in euros, the coupon (what to do to pay less, such as buying several, with the total for each quantity and the dates of the offer), the notes under the price (promotion dates, lowest earlier price), every picture of that color, the badges, the seller and the condition, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller, the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.at product page, a product that is gone, or a postcode the site does not know, fails with an error that says so. The site takes Austrian postcodes only. Texts are in German.

### How do I automatically get Decathlon Austria product on decathlon.at?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/get-product

### Is there a decathlon.at API to get Decathlon Austria product?

You do not need one. "Get Decathlon Austria product" drives the real decathlon.at pages in a browser, so it works whether or not decathlon.at offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, review_count, item_group_id, discount_label, shipping_price, home_delivery_cost.

### Do I need to be logged in to decathlon.at?

No. It only uses pages of decathlon.at that are reachable without signing in.

### Does it change anything on decathlon.at, or only read data?

It only reads. It looks things up on decathlon.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.at/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.at/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.at/get-product
