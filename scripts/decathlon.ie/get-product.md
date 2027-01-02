# Get Decathlon Ireland product

Automatically get Decathlon Ireland product on decathlon.ie. Fetch one Decathlon Ireland (decathlon.ie) product page from its link (as returned by Search Decathlon Ireland products), optionally for an Irish Eircode. Returns the name, brand, description, badges, rating, review count and the reviews the page shows first, the colour the link opens, the price the page shows and the struck-through price before a discount in euros, the coupon (what to do to pay less, such as buying several, with the total for each quantity and its dates), the bundles the page sells of the product with others and their total price, the notes under the price (promotion dates, lowest price in 30 days), every picture of that colour, the delivery and pickup lines of the page with the Eircode they are for, and the sizes of that colour: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colours of the product with their link. A link that is not a decathlon.ie product page, a link the site sends to another product, and an Eircode the site does not know fail with an error that says so. The site's postcode picker takes only Irish Eircodes.

- Site: decathlon.ie
- Address: `reduck/decathlon.ie/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ie/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.ie/p/...), as returned by Search Decathlon Ireland products.
- `zipCode` (string, optional): A full Irish Eircode, for example "D02 X285": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The link of the product page read, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows before a size is picked, in euros, without the coupon (the price of each size is in variants). Null when the page shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: buy several (Buy More for Less, then the total for each quantity, such as 2 for €22.32), type a code or be a member. Several are separated by a semicolon. Null when the page shows none. A set with other products is in bundles.
- `images` (array, required): Every picture of the colour the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The Eircode the home delivery line names, as the page writes it, once one is set: every delivery and pickup line is then for that place. Null when none is set.
- `variants` (array, required): The sizes of the colour the link opens, in the page's order.
- `condition` (string | null, required): The second-hand badge of the page, as written, with the grade when the page shows a single one. Null for a new product, as the page then shows none.
- `list_price` (number | null, required): The struck-through price the page shows beside price, in euros. Null when it shows none.
- `availability` (string | null, required): The stock badge of the page (Last chance), else the first delivery or pickup line of an option the shopper can get, mode, status and stock as written, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required): Null when there are no reviews.
- `shipping_price` (number | null, required): 0 when the page shows the free home delivery badge. Null otherwise: the page shows no other delivery price, with or without an Eircode.
- `brand` (string | null, optional)
- `color` (string | null, optional): The colour the link opens.
- `badges` (array, optional): Every badge above the name, as written (Last chance, Bundle Deal), the coupon included.
- `seller` (string | null, optional): The seller of the offer of price (Decathlon or a marketplace seller).
- `bundles` (array, optional): The sets the page sells of this product with others (Get the bundle), online only. Empty when it shows none.
- `reviews` (array | null, optional): The reviews the page shows first. Empty when there are none, null when they did not load.
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as written: the promotion's dates, the lowest price in 30 days. Empty when there are none.
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `discount_label` (string | null, optional): The discount, as the page writes it (22% off). Null when it shows none.
- `condition_options` (array, optional): The grades a second-hand product is offered in, as written. Empty when the page offers no choice.

## FAQ

### What does "Get Decathlon Ireland product" do?

Fetch one Decathlon Ireland (decathlon.ie) product page from its link (as returned by Search Decathlon Ireland products), optionally for an Irish Eircode. Returns the name, brand, description, badges, rating, review count and the reviews the page shows first, the colour the link opens, the price the page shows and the struck-through price before a discount in euros, the coupon (what to do to pay less, such as buying several, with the total for each quantity and its dates), the bundles the page sells of the product with others and their total price, the notes under the price (promotion dates, lowest price in 30 days), every picture of that colour, the delivery and pickup lines of the page with the Eircode they are for, and the sizes of that colour: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colours of the product with their link. A link that is not a decathlon.ie product page, a link the site sends to another product, and an Eircode the site does not know fail with an error that says so. The site's postcode picker takes only Irish Eircodes.

### How do I automatically get Decathlon Ireland product on decathlon.ie?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/get-product

### Is there a decathlon.ie API to get Decathlon Ireland product?

You do not need one. "Get Decathlon Ireland product" drives the real decathlon.ie pages in a browser, so it works whether or not decathlon.ie offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, bundles, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, review_count, item_group_id, discount_label, shipping_price, condition_options.

### Do I need to be logged in to decathlon.ie?

No. It only uses pages of decathlon.ie that are reachable without signing in.

### Does it change anything on decathlon.ie, or only read data?

It only reads. It looks things up on decathlon.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ie/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ie/get-product
