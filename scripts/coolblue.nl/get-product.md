# Get Coolblue product

Automatically get Coolblue product on coolblue.nl. Get the full details of one Coolblue Netherlands product: price, reviews, specifications, pros and cons.

- Site: coolblue.nl
- Address: `reduck/coolblue.nl/get-product`
- Updated: 2026-12-27 (v10)
- Author: Reduck AI (reduck)

## About

Use it to check one product on coolblue.nl before you buy. You get the price and the price before the reduction, availability, review scores, images, description, pros and cons, what is in the box and the full specifications. It also gives the price of the refurbished offer when there is one. Texts are in Dutch. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/get-product
```

## Input

- `product` (string, required): Coolblue product number (the product_id of Search Coolblue products) or a product link, for example https://www.coolblue.nl/product/920296/bluebuilt-nexum-silent-click-draadloze-muis.html.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words (Dutch), with its condition: a manufacturer's cashback to claim after the purchase or a discount for trading in an old device, for example € 25,- cashback, then its explanation. With several, all of them. price never includes it. Null when the page shows none.
- `rating` (number | null, required): Average review score out of rating_max (10), as Coolblue gives it. Null when the product has no review.
- `delivery` (string | null, required): The delivery line the page shows under the order button, in Dutch, for example Gratis bezorgd wanneer het jou uitkomt. Null when the product cannot be ordered.
- `ships_to` (string | null, required): The place the page names for its delivery line. Null: Coolblue's product page names none, its delivery is one promise for the Netherlands.
- `condition` (string | null, required): The condition the title shows for the offer of price, with its grade in Dutch when it has one, for example Refurbished (Zo goed als nieuw). Null when the page shows none, as for a new product. The second-chance offer is second_chance_price.
- `requested` (string, required): The product number or link as the caller gave it.
- `product_id` (string, required)
- `availability` (string | null, required): The stock text the page shows beside the price, in Dutch, for example Op voorraad, Tijdelijk uitverkocht or Pre-order. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Delivery cost in euros: 0 when the page says delivery is free. Null when the page gives no amount, or when the product cannot be ordered.
- `cons` (array, optional)
- `pros` (array, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in euros, VAT included, without the coupon.
- `images` (array, optional)
- `currency` (string | null, optional)
- `breadcrumb` (array, optional): Category path, from the top category to the product.
- `highlights` (array, optional)
- `list_price` (number | null, optional): Reference price in euros that the site shows struck through, null when none is shown.
- `manual_url` (string | null, optional)
- `rating_max` (integer, optional): The top of Coolblue's review scale: 10.
- `description` (string | null, optional)
- `promo_label` (string | null, optional): The promotion label on the page, in Dutch, for example a cashback, a warranty, a gift or a reduction already in the price. Null when the page shows none.
- `product_type` (string | null, optional): The product's category, in Dutch.
- `aspect_ratings` (array, optional): Average score out of 10 for each aspect the reviewers rate, in Dutch.
- `specifications` (array, optional): The specifications as the site groups them, names and values in Dutch.
- `included_in_box` (array, optional)
- `list_price_type` (string | null, optional): What list_price is, as Coolblue names it, for example MSRP (the manufacturer's recommended price).
- `coolblues_choice` (string | null, optional): What Coolblue chose this product for, in Dutch. Null when it is not a choice.
- `manufacturer_code` (string | null, optional)
- `pre_order_promise` (string | null, optional): The release text the page shows under a pre-order, in Dutch, for example Verwacht op 23-02-2027. Null for a product that is not a pre-order.
- `availability_state` (string | null, optional): Availability as Coolblue codes it in its data, for example OnStock, TemporaryOutOfStock or PreOrder.
- `rating_distribution` (array, optional): Number of reviews for each number of stars (1 to 5).
- `second_chance_price` (number | null, optional): Price in euros of Coolblue's second-chance (refurbished or returned) offer of this product, null when there is none.
- `expected_release_date` (string | null, optional)

## FAQ

### What does "Get Coolblue product" do?

Get one product of Coolblue Netherlands (coolblue.nl) by its product number or product link. Returns the title, brand, price and the reference price before the reduction in euros, coupon, promotion label, availability, the review score out of 10 as Coolblue gives it, the review count, the count of reviews for each number of stars and the score for each aspect, the images, the description, pros and cons, highlights, what is in the box, the specifications in their groups, the manufacturer code, the category path, the price of the second-chance (refurbished) offer, Coolblue's choice and the manual link. coupon is a saving that price does not include, such as a manufacturer's cashback or a trade-in discount, with its conditions. Texts are in Dutch. An unknown product number fails with an error that says so.

### How do I automatically get Coolblue product on coolblue.nl?

Ask an AI agent connected to Reduck to run reduck/coolblue.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/get-product

### Is there a coolblue.nl API to get Coolblue product?

You do not need one. "Get Coolblue product" drives the real coolblue.nl pages in a browser, so it works whether or not coolblue.nl offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, cons, name, pros, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, requested, breadcrumb, highlights, list_price, manual_url, product_id, rating_max, description, promo_label, availability, product_type, review_count, aspect_ratings, shipping_price, specifications, included_in_box, list_price_type, coolblues_choice, manufacturer_code, pre_order_promise, availability_state, rating_distribution, second_chance_price, expected_release_date.

### Do I need to be logged in to coolblue.nl?

No. It only uses pages of coolblue.nl that are reachable without signing in.

### Does it change anything on coolblue.nl, or only read data?

It only reads. It looks things up on coolblue.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.nl/get-product
