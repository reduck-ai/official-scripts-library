# Get Coolblue Belgium product

Automatically get Coolblue Belgium product on coolblue.be. Get one product of Coolblue Belgium (coolblue.be) by its product number or product link, in Dutch, French or English. Returns the name, brand, product type, price and the reference price before the reduction in euros, coupon, promotion label, condition of a refurbished product, stock text, delivery line and delivery cost, the images, the review score out of 10 as Coolblue gives it, the review count and the count for each number of stars, the description, pros and cons, highlights, the specifications in their groups, the category path, the price of the second-chance offer and Coolblue's choice. coupon is a saving that price does not include, such as a manufacturer's cashback or a trade-in discount, with its conditions. Delivery is one promise for all of Belgium. An unknown product number fails with an error that says so.

- Site: coolblue.be
- Address: `reduck/coolblue.be/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.be/get-product
```

## Input

- `product` (string, required): A Coolblue Belgium product number (the number after /product/ in a link) or a product link.
- `language` (string, optional): Language of the page when a product number is given: nl (Dutch, the default), fr (French) or en (English). A link keeps its own language.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros, VAT included, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words and language, with its condition: a manufacturer's cashback to claim after the purchase or a discount for trading in an old device, for example € 50,- cashback, then its explanation. With several, all of them. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average review score out of rating_max (10), null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line under the order button, null when the product cannot be ordered.
- `ships_to` (string | null, required): The place the page names for its delivery line. Null: Coolblue's product page names none, its delivery is one promise for Belgium.
- `condition` (string | null, required): The condition the title shows for the offer of price, with its grade in the page's language when it has one, for example Refurbished (Zo goed als nieuw). Null when the page shows none, as for a new product. The second-chance offer is second_chance_price.
- `product_id` (string, required): Coolblue product number.
- `availability` (string | null, required): The stock text beside the price, in the page's language, for example Morgen geleverd or Tijdelijk uitverkocht.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the delivery line says delivery is free; null when it gives no amount.
- `cons` (array, optional)
- `pros` (array, optional)
- `brand` (string | null, optional)
- `categories` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The reference price in euros shown struck through beside the price, null when none is shown.
- `rating_max` (integer, optional)
- `description` (string | null, optional)
- `promo_label` (string | null, optional): The promotion label on the page, in its language, for example a cashback, a warranty, a gift or a bundle reduction already in the price. Null when the page shows none.
- `product_type` (string | null, optional)
- `specifications` (array, optional)
- `list_price_type` (string | null, optional)
- `coolblues_choice` (string | null, optional)
- `pre_order_promise` (string | null, optional)
- `availability_state` (string | null, optional)
- `rating_distribution` (array, optional)
- `second_chance_price` (number | null, optional)

## FAQ

### What does "Get Coolblue Belgium product" do?

Get one product of Coolblue Belgium (coolblue.be) by its product number or product link, in Dutch, French or English. Returns the name, brand, product type, price and the reference price before the reduction in euros, coupon, promotion label, condition of a refurbished product, stock text, delivery line and delivery cost, the images, the review score out of 10 as Coolblue gives it, the review count and the count for each number of stars, the description, pros and cons, highlights, the specifications in their groups, the category path, the price of the second-chance offer and Coolblue's choice. coupon is a saving that price does not include, such as a manufacturer's cashback or a trade-in discount, with its conditions. Delivery is one promise for all of Belgium. An unknown product number fails with an error that says so.

### How do I automatically get Coolblue Belgium product on coolblue.be?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/get-product

### Is there a coolblue.be API to get Coolblue Belgium product?

You do not need one. "Get Coolblue Belgium product" drives the real coolblue.be pages in a browser, so it works whether or not coolblue.be offers an API for this.

### What information do I need to provide?

Required: product. Optional: language.

### What does it return?

It returns url, cons, name, pros, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, categories, highlights, list_price, product_id, rating_max, description, promo_label, availability, product_type, review_count, shipping_price, specifications, list_price_type, coolblues_choice, pre_order_promise, availability_state, rating_distribution, second_chance_price.

### Do I need to be logged in to coolblue.be?

No. It only uses pages of coolblue.be that are reachable without signing in.

### Does it change anything on coolblue.be, or only read data?

It only reads. It looks things up on coolblue.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.be/get-product
