# Get Decathlon Croatia product

Automatically get Decathlon Croatia product on decathlon.hr. Fetch one Decathlon Croatia (decathlon.hr) product page from its link, as returned by Search Decathlon Croatia products. Returns the name, brand, description, badges, the color the link opens, the price the page shows and the price before a discount in euros, the notes under the price (the reference price of 10.09.2026, the lowest price in 30 days, VAT), every picture of that color, rating, review count and the first reviews, the delivery and pickup lines of the page, and the sizes of that color: each with its sku id, price, stock and seller. Also lists the other colors with their link. Pass zipCode (a Croatian postcode) to also get the Decathlon stores nearest to it with their stock, as the page's store picker gives them: the delivery lines of the page are for the whole country and do not change with it. A link that is not a decathlon.hr product page, a product that is gone, or a link the site sends to another product fails with an error that says so. Texts are in Croatian.

- Site: decathlon.hr
- Address: `reduck/decathlon.hr/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.hr/p/...), as returned by Search Decathlon Croatia products. The link picks the color.
- `zipCode` (string, optional): A Croatian postcode, for example "21000": stores then lists the Decathlon stores nearest to it, with the stock of the size the page takes first.

## Output

- `url` (string, required): The product page the browser ended on: the form this script takes.
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows, in euros, VAT included.
- `coupon` (null, required): Always null: the page shows no coupon or code to pay less, and the site takes no voucher.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, as written. Null when the page shows none.
- `ships_to` (string | null, required): Always null: the page names no place for its delivery lines, which are for the whole country.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): Always null: the page states no condition.
- `availability` (string | null, required): The first delivery or pickup line of an option the shopper can get, mode and status as written, or the page's words for sold out (Nema na zalihi). Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): The badges above the name, as written (Kraj kolekcije).
- `seller` (string | null, optional)
- `stores` (array | null, optional): The Decathlon stores nearest to zipCode, with their stock of the selected size. Null without zipCode.
- `reviews` (array | null, optional): The first reviews the page shows. Empty when it has none, null when they did not load.
- `model_id` (string, optional): The ID the page shows, one per color.
- `fulfilment` (array, optional): Every line of the page's delivery and pickup block, in its order. The pickup in a Decathlon store has no status: pass zipCode for the stores.
- `list_price` (number | null, optional): The price before a discount or a price drop, in euros. Null when the page shows none.
- `product_id` (string, optional): The id of the product, the same for all its colors.
- `description` (string | null, optional)
- `price_notes` (array, optional): The small lines under the price, as written.
- `other_colors` (array, optional)
- `selected_sku` (string | null, optional): The sku id of the size the delivery lines and the store stock are for: the first that can be bought.
- `discount_label` (string | null, optional): The discount, as the page writes it (-15%).

## FAQ

### What does "Get Decathlon Croatia product" do?

Fetch one Decathlon Croatia (decathlon.hr) product page from its link, as returned by Search Decathlon Croatia products. Returns the name, brand, description, badges, the color the link opens, the price the page shows and the price before a discount in euros, the notes under the price (the reference price of 10.09.2026, the lowest price in 30 days, VAT), every picture of that color, rating, review count and the first reviews, the delivery and pickup lines of the page, and the sizes of that color: each with its sku id, price, stock and seller. Also lists the other colors with their link. Pass zipCode (a Croatian postcode) to also get the Decathlon stores nearest to it with their stock, as the page's store picker gives them: the delivery lines of the page are for the whole country and do not change with it. A link that is not a decathlon.hr product page, a product that is gone, or a link the site sends to another product fails with an error that says so. Texts are in Croatian.

### How do I automatically get Decathlon Croatia product on decathlon.hr?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/get-product

### Is there a decathlon.hr API to get Decathlon Croatia product?

You do not need one. "Get Decathlon Croatia product" drives the real decathlon.hr pages in a browser, so it works whether or not decathlon.hr offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, seller, stores, reviews, currency, delivery, model_id, ships_to, variants, condition, fulfilment, list_price, product_id, description, price_notes, availability, other_colors, review_count, selected_sku, discount_label, shipping_price.

### Do I need to be logged in to decathlon.hr?

No. It only uses pages of decathlon.hr that are reachable without signing in.

### Does it change anything on decathlon.hr, or only read data?

It only reads. It looks things up on decathlon.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.hr/get-product
