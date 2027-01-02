# Get Decathlon Mexico product

Automatically get Decathlon Mexico product on decathlon.com.mx. Fetch one Decathlon Mexico (decathlon.com.mx) product page from its link (as returned by Search Decathlon Mexico products), optionally for a Mexican postcode. Returns the name, brand, description, badges, rating, review count and the first reviews of the page, the color the link opens, the price the page shows and the struck-through price before a discount in Mexican pesos, the notes under the price (promotion dates, lowest price of the last 30 days), every picture of that color, the seller and the condition, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, seller, condition and whether it can be bought. Also lists the other colors of the product with their link. The page gives no delivery price, only that a fee can apply. A link that is not a decathlon.com.mx product page, a product that is gone, or a postcode the site does not know, fails with an error that says so. The site delivers only in Mexico. Texts are in Spanish.

- Site: decathlon.com.mx
- Address: `reduck/decathlon.com.mx/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.com.mx/p/...), as returned by Search Decathlon Mexico products.
- `zipCode` (string, optional): A Mexican postcode (código postal), for example "06600": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The product page the browser ended on, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first, in Mexican pesos (the price of each size is in variants). Null when the page shows no price.
- `coupon` (string | null, required): What the shopper must do to pay less than price (a code, a coupon, buying several, a membership) and what it saves, as the page's badges write it; several are joined by "; ". Null when the page shows none, as for most products.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: MXN. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it (06600), once one is set. Null when none is set: the lines are then the page's for no postcode.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): The condition the page shows as selected, as written, for a used or refurbished product. Null when the page shows none, as for a new product.
- `availability` (string | null, required): The first delivery or pickup line of an option the shopper can get, mode and status as written, with its stock line when it has one, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page shows no delivery price, with or without a postcode. home_delivery_cost gives the one in the page's data.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): The badges above the name, as written (Últimas piezas, Promoción).
- `seller` (string | null, optional): The seller of the offer of price.
- `reviews` (array | null, optional): The few reviews the product page shows. Empty when it has none, null when they did not load in time.
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order.
- `list_price` (number | null, optional): The struck-through price before a discount, in Mexican pesos. Null when the page shows none.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as written: promotion dates, lowest price, delivery fee.
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `discount_label` (string | null, optional): The discount, as the page writes it (10 % de descuento). Null when none is shown.
- `home_delivery_cost` (number | null, optional): The cost of home delivery for the offer of price, in Mexican pesos, from the page's own data. The page does not show it, and it does not say if a larger basket gets free delivery.

## FAQ

### What does "Get Decathlon Mexico product" do?

Fetch one Decathlon Mexico (decathlon.com.mx) product page from its link (as returned by Search Decathlon Mexico products), optionally for a Mexican postcode. Returns the name, brand, description, badges, rating, review count and the first reviews of the page, the color the link opens, the price the page shows and the struck-through price before a discount in Mexican pesos, the notes under the price (promotion dates, lowest price of the last 30 days), every picture of that color, the seller and the condition, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, seller, condition and whether it can be bought. Also lists the other colors of the product with their link. The page gives no delivery price, only that a fee can apply. A link that is not a decathlon.com.mx product page, a product that is gone, or a postcode the site does not know, fails with an error that says so. The site delivers only in Mexico. Texts are in Spanish.

### How do I automatically get Decathlon Mexico product on decathlon.com.mx?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/get-product

### Is there a decathlon.com.mx API to get Decathlon Mexico product?

You do not need one. "Get Decathlon Mexico product" drives the real decathlon.com.mx pages in a browser, so it works whether or not decathlon.com.mx offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, review_count, item_group_id, discount_label, shipping_price, home_delivery_cost.

### Do I need to be logged in to decathlon.com.mx?

No. It only uses pages of decathlon.com.mx that are reachable without signing in.

### Does it change anything on decathlon.com.mx, or only read data?

It only reads. It looks things up on decathlon.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.mx/get-product
