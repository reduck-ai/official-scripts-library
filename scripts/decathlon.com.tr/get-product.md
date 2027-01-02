# Get Decathlon Türkiye product

Automatically get Decathlon Türkiye product on decathlon.com.tr. Fetch one Decathlon Türkiye (decathlon.com.tr) product page from its link (as returned by Search Decathlon Türkiye products), optionally for a Turkish postcode. Returns the name, brand, description, badges, rating and review count, the latest reviews the page shows, the color the link opens, the price the page shows and the struck-through price before a discount in Turkish lira, the coupon (what to do to pay less, such as buying several, with what it saves and its dates), the notes under the price (promotion dates, delivery fee), every picture of that color, the stock, delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. The page gives no delivery price, only that a fee can apply. A link that is not a decathlon.com.tr product page, or a postcode the site does not know, fails with an error that says so. The site delivers only in Türkiye. Texts are in Turkish.

- Site: decathlon.com.tr
- Address: `reduck/decathlon.com.tr/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.com.tr/p/...), as returned by Search Decathlon Türkiye products.
- `zipCode` (string, optional): A Turkish postcode, for example "34710": the delivery lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The link of the product page read, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows, in Turkish lira, without the coupon, for the color the link opens (the price of each size is in variants). Null when it shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: buy several (ÇOK AL AZ ÖDE ; 3 al %10 kazan ; Promosyon 25 Ara 2026 tarihinden 31 Ara 2026 tarihine kadar geçerlidir), or the price for each quantity. Several parts are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: TRY. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it, once one is set. Null when none is set.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): Decathlon's code for the condition of the offer when it is not new (for example SECOND_HAND_LIKE_NEW). Null for a new product, as the page then shows none.
- `availability` (string | null, required): The stock line of the page (Stokta yok, Stokta 6 adet), else the first delivery or pickup line of an option the shopper can get, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page only says that a delivery fee can apply, with no amount.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): The badges of the product, as the page writes them.
- `seller` (string | null, optional): The seller of the offer (Decathlon or a marketplace seller).
- `reviews` (array | null, optional): The latest reviews, as the page shows them (three at most). Null when they could not be read.
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every option of the page's delivery and pickup block, in its order.
- `list_price` (number | null, optional): The struck-through price before a discount, in Turkish lira. Null when the page shows none.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as the page writes them: promotion dates, lowest earlier price, delivery fee note.
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `discount_label` (string | null, optional): The discount, as the page writes it (%10 indirim). Null when it shows none.

## FAQ

### What does "Get Decathlon Türkiye product" do?

Fetch one Decathlon Türkiye (decathlon.com.tr) product page from its link (as returned by Search Decathlon Türkiye products), optionally for a Turkish postcode. Returns the name, brand, description, badges, rating and review count, the latest reviews the page shows, the color the link opens, the price the page shows and the struck-through price before a discount in Turkish lira, the coupon (what to do to pay less, such as buying several, with what it saves and its dates), the notes under the price (promotion dates, delivery fee), every picture of that color, the stock, delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. The page gives no delivery price, only that a fee can apply. A link that is not a decathlon.com.tr product page, or a postcode the site does not know, fails with an error that says so. The site delivers only in Türkiye. Texts are in Turkish.

### How do I automatically get Decathlon Türkiye product on decathlon.com.tr?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/get-product

### Is there a decathlon.com.tr API to get Decathlon Türkiye product?

You do not need one. "Get Decathlon Türkiye product" drives the real decathlon.com.tr pages in a browser, so it works whether or not decathlon.com.tr offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, review_count, item_group_id, discount_label, shipping_price.

### Do I need to be logged in to decathlon.com.tr?

No. It only uses pages of decathlon.com.tr that are reachable without signing in.

### Does it change anything on decathlon.com.tr, or only read data?

It only reads. It looks things up on decathlon.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.tr/get-product
