# Get Decathlon Portugal product

Automatically get Decathlon Portugal product on decathlon.pt. Fetch one Decathlon Portugal (decathlon.pt) product page from its link (as returned by Search Decathlon Portugal products), optionally for a Portuguese postcode. Returns the name, brand, description, badges, rating, review count and the reviews the page shows first, the color the link opens, the price the page shows and the struck-through price before a discount in euros with the promotion's dates as written, every picture of that color, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.pt product page, a link the site sends to another product, and a postcode the site does not know fail with an error that says so. The site delivers only in Portugal. Texts are in Portuguese.

- Site: decathlon.pt
- Address: `reduck/decathlon.pt/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.pt/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.pt/p/...), as returned by Search Decathlon Portugal products.
- `zipCode` (string, optional): A Portuguese postcode, for example "8000-138": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The link of the product page read, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows before a size is picked, in euros, without the coupon (the price of each size is in variants). Null when the page shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: type a code, buy several units, or buy a larger quantity (with the price of each quantity). Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it (8000-138), once one is set: every delivery and pickup line is then for that place. Null when none is set.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): The second-hand badge of the page, as written (SEGUNDA VIDA), with the grade when the page shows a single one. Null for a new product, as the page then shows none.
- `availability` (string | null, required): The stock badge of the page (ÚLTIMAS UNIDADES), else the first delivery or pickup line of an option the shopper can get, mode, status and stock as written, else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required): Null when there are no reviews.
- `shipping_price` (number | null, required): 0 when the page shows the free home delivery badge. Null otherwise: the page shows no other delivery price, with or without a postcode.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): The badges above the name, as written (ÚLTIMAS UNIDADES, SEGUNDA VIDA).
- `seller` (string | null, optional): The seller of the offer of price (Decathlon or a marketplace seller).
- `reviews` (array | null, optional): The reviews the page shows first. Empty when there are none, null when they did not load.
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order.
- `list_price` (number | null, optional): The struck-through price the page shows beside price, in euros. Null when it shows none.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as written: the promotion's dates, the recommended price (PVPR). Empty when there are none.
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `discount_label` (string | null, optional): The discount, as the page writes it. Null when it shows none.
- `condition_options` (array, optional): The grades a second-hand product is offered in, as written (Muito bom, Bom). Empty when the page offers no choice.

## FAQ

### What does "Get Decathlon Portugal product" do?

Fetch one Decathlon Portugal (decathlon.pt) product page from its link (as returned by Search Decathlon Portugal products), optionally for a Portuguese postcode. Returns the name, brand, description, badges, rating, review count and the reviews the page shows first, the color the link opens, the price the page shows and the struck-through price before a discount in euros with the promotion's dates as written, every picture of that color, the delivery and pickup lines of the page with the postcode they are for, and the sizes of that color: each with its sku id, offer id, price and list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.pt product page, a link the site sends to another product, and a postcode the site does not know fail with an error that says so. The site delivers only in Portugal. Texts are in Portuguese.

### How do I automatically get Decathlon Portugal product on decathlon.pt?

Ask an AI agent connected to Reduck to run reduck/decathlon.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pt/get-product

### Is there a decathlon.pt API to get Decathlon Portugal product?

You do not need one. "Get Decathlon Portugal product" drives the real decathlon.pt pages in a browser, so it works whether or not decathlon.pt offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, price_notes, availability, other_colors, review_count, item_group_id, discount_label, shipping_price, condition_options.

### Do I need to be logged in to decathlon.pt?

No. It only uses pages of decathlon.pt that are reachable without signing in.

### Does it change anything on decathlon.pt, or only read data?

It only reads. It looks things up on decathlon.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.pt/get-product
