# Get Coolblue Germany product

Automatically get Coolblue Germany product on coolblue.de. Get the full details of one Coolblue Germany product: price, score, specifications, pros and cons.

- Site: coolblue.de
- Address: `reduck/coolblue.de/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Give it a product number or link. You also get what is in the box, the second-chance price and the manual link. Texts are in German. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/get-product
```

## Input

- `product` (string, required): Coolblue product number (the product_id of Search Coolblue Germany products) or a coolblue.de product link, e.g. https://www.coolblue.de/produkt/920184/bluebuilt-hdmi-2-1-kabel-1-5-meter-90-adapter.html.
- `zipCode` (string, optional): A German postcode (Postleitzahl), e.g. 10115: delivery, stock and cost are then those the page shows for it. Without it, the page's default promise for Germany.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `coupon` (string | null, required): The promotion label of the page that names a saving the shopper gets by doing something, with the first sentence of its explanation, in German, e.g. Bis zu 535 € Eintauschrabatt: Tausche dein altes Smartphone ein und erhalte bis zu 535 Euro Rabatt auf dein neues iPhone. Null when the page shows none.
- `rating` (number | null, required): Average review score out of rating_max (10), as Coolblue gives it; null with no review.
- `condition` (string | null, required): The condition the page shows for the offer of price. Null: Coolblue's product page shows none for its new offer; the second-chance offer is second_chance_price.
- `requested` (string, required)
- `product_id` (string, required)
- `availability` (string | null, required): The stock or delivery text the page shows beside the price, in German, for example Morgen geliefert or Momentan ausverkauft. Null when the page shows none.
- `review_count` (integer | null, required)
- `cons` (array, optional)
- `pros` (array, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in euros, VAT included.
- `images` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line the page shows above the order button, in German, for example Geliefert am Montag. Null when the product cannot be ordered.
- `ships_to` (string | null, optional): The postcode the page names beside its delivery line, e.g. 18055. Null when it names none: the delivery line is then Coolblue's default promise for Germany.
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional)
- `manual_url` (string | null, optional)
- `rating_max` (integer, optional): The top of Coolblue's review scale: 10.
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `aspect_ratings` (array, optional)
- `shipping_price` (number | null, optional): Delivery cost in euros: 0 when the page says that delivery is free, else the price of a delivery at any time of the day; a chosen part of the day costs more. Null when the product cannot be ordered, or when the page gave no cost.
- `specifications` (array, optional)
- `included_in_box` (array, optional)
- `list_price_type` (string | null, optional)
- `coolblues_choice` (string | null, optional)
- `manufacturer_code` (string | null, optional)
- `pre_order_promise` (string | null, optional): The release text the page shows under a pre-order, in German. Null for a product that is not a pre-order.
- `availability_state` (string | null, optional): Availability as Coolblue codes it in its data, for example OnStock, TemporaryOutOfStock or PreOrder.
- `rating_distribution` (array, optional)
- `second_chance_price` (number | null, optional)
- `expected_release_date` (string | null, optional)

## FAQ

### What does "Get Coolblue Germany product" do?

Get one product of Coolblue Germany (coolblue.de) by its product number or product link, with an optional German postcode for the delivery line. Returns the title, brand, price and the reference price before the reduction in euros, availability, the delivery line and cost and the postcode they are for, the review score out of 10 as Coolblue gives it, the review count, the count of reviews for each number of stars and the score for each aspect, the images, the description, pros and cons, highlights, what is in the box, the specifications in their groups, the manufacturer code, the category path, the price of the second-chance offer, Coolblue's choice and the manual link. Texts are in German. An unknown product number fails with an error that says so.

### How do I automatically get Coolblue Germany product on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/get-product

### Is there a coolblue.de API to get Coolblue Germany product?

You do not need one. "Get Coolblue Germany product" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, cons, name, pros, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, requested, breadcrumb, highlights, list_price, manual_url, product_id, rating_max, description, availability, product_type, review_count, aspect_ratings, shipping_price, specifications, included_in_box, list_price_type, coolblues_choice, manufacturer_code, pre_order_promise, availability_state, rating_distribution, second_chance_price, expected_release_date.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It only reads. It looks things up on coolblue.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/get-product
