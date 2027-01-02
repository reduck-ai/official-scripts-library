# Get Decathlon Canada product

Automatically get Decathlon Canada product on decathlon.ca. Fetch one Decathlon Canada (decathlon.ca) product page from its link, as returned by Search Decathlon Canada products, optionally for a Canadian postcode. Returns the name, brand, description, rating and review count, the colour the link opens, the price the page shows first (that of the first size) and the struck-through price before a discount, in Canadian dollars before taxes as the site shows them, every picture of that colour, the seller and condition, the delivery and pickup lines of the page (Home delivery: Get it by ...) with the postcode they are for, and the sizes of that colour, each with its sku id, offer id, price, list price, seller and whether it can be bought. Also lists the other colours with their link. A link that is not a decathlon.ca product page, or a postcode the site does not know, fails with an error that says so. The site takes Canadian postcodes only. Texts are in English.

- Site: decathlon.ca
- Address: `reduck/decathlon.ca/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.ca/en/p/...), as returned by Search Decathlon Canada products.
- `zipCode` (string, optional): A full Canadian postcode, for example "V6B 1A1": the delivery and pickup lines are then for that place, as the page's postcode picker sets it. Without it, the page's lines for no postcode.

## Output

- `url` (string, required): The product page link the browser ended on, without its query: the form this script takes.
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows first, in Canadian dollars before taxes: that of the first size, without a coupon. Null when no size has a price.
- `coupon` (string | null, required): The coupon line the page draws under the price, as written: the price with the coupon, its code to type at checkout, and its end date. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, null when no one rated it.
- `currency` (string | null, required): CAD. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written, with its stock line when it has one (Home delivery: Get it by Tue, Jan 5 - 2 in stock). Null when the page shows none, as for some remote postcodes and for workshop services.
- `ships_to` (string | null, required): The postcode the home delivery line names, as the page writes it (V6B 1A1), once one is set. Null when none is set (the lines are then the page's for no postcode), and for a workshop service, which is booked in a store.
- `variants` (array, required)
- `condition` (string | null, required): Decathlon's code for the condition of the offer when it is not new (for example SECOND_HAND_LIKE_NEW); null for a new product, as the page then shows none.
- `availability` (string | null, required): Out of stock, as written beside the price, when no size can be bought. Else the first delivery or pickup line of an option the shopper can get, mode and status as written (Home delivery: Get it by Mon, Dec 21), else the first line shown. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page shows no delivery price, with or without a postcode.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `seller` (string | null, optional)
- `model_id` (string | null, optional)
- `fulfilment` (array, optional): Every line of the page's How to get it block, in its order.
- `list_price` (number | null, optional): The struck-through price before the discount, when the page shows one.
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)

## FAQ

### What does "Get Decathlon Canada product" do?

Fetch one Decathlon Canada (decathlon.ca) product page from its link, as returned by Search Decathlon Canada products, optionally for a Canadian postcode. Returns the name, brand, description, rating and review count, the colour the link opens, the price the page shows first (that of the first size) and the struck-through price before a discount, in Canadian dollars before taxes as the site shows them, every picture of that colour, the seller and condition, the delivery and pickup lines of the page (Home delivery: Get it by ...) with the postcode they are for, and the sizes of that colour, each with its sku id, offer id, price, list price, seller and whether it can be bought. Also lists the other colours with their link. A link that is not a decathlon.ca product page, or a postcode the site does not know, fails with an error that says so. The site takes Canadian postcodes only. Texts are in English.

### How do I automatically get Decathlon Canada product on decathlon.ca?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/get-product

### Is there a decathlon.ca API to get Decathlon Canada product?

You do not need one. "Get Decathlon Canada product" drives the real decathlon.ca pages in a browser, so it works whether or not decathlon.ca offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, coupon, images, rating, seller, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, description, availability, other_colors, review_count, item_group_id, shipping_price.

### Do I need to be logged in to decathlon.ca?

No. It only uses pages of decathlon.ca that are reachable without signing in.

### Does it change anything on decathlon.ca, or only read data?

It only reads. It looks things up on decathlon.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ca/get-product
