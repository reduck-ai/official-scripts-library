# Get CHECK24 product

Automatically get CHECK24 product on check24.de. Fetch one product of the CHECK24 price comparison (preisvergleich.check24.de, Germany) from its link or its id, as Search CHECK24 products returns them. CHECK24 compares the offers of shops: price is the offer the page shows first, seller names its shop, and offers lists every offer with its seller, price, shipping cost, delivery, condition, voucher code, return days and link. Most offers are bought at the shop; those with bought_on_check24 true are bought on CHECK24. Prices are totals in euros: they include the shipping cost, which shipping_included gives, so shipping_price is 0. Also returns the name, brand, pictures, saving against the average best price of the last 90 days when the page shows one, rating and review count, CHECK24's product score, technical details, the other versions of the product (color, size) with their ids, and the price history. A new product is shown first when there is one: pass condition to get the price of the used offers. A product that no shop sells now has a null price, no offers, and the page's words in availability. CHECK24 shows no struck price on this page, and names no delivery place: delivery is for Germany. Its reviews are on other sites. An unknown id fails with an error that says so. Texts are in German.

- Site: check24.de
- Address: `reduck/check24.de/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/check24.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/check24.de/get-product
```

## Input

- `product` (string, required): The product's link or its id (13 letters and digits), both from Search CHECK24 products, e.g. 9ANYCS675AYGQ.
- `condition` (string, optional): Show the used offers first, in this condition. Omit for the page's default, or for a link that already names a condition.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The total price of the offer the page shows first, shipping included, in currency. Null when no shop sells the product now.
- `coupon` (string | null, required): The voucher code of the offer of price and what it saves, in the page's words. price does not include it. Null when there is none.
- `images` (array, required)
- `offers` (array, required): Every offer, new and used. Empty when no shop sells the product now.
- `rating` (number | null, required): Average stars out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): The condition of the offer of price when it is used or refurbished. Null when the page states none.
- `list_price` (number | null, required): Null: the page strikes no price. saving_label gives the saving it shows.
- `availability` (string | null, required): The delivery line of the offer of price, in the page's words, or the page's words when no shop sells the product now.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to price: 0, as price includes it. Null when the page shows no delivery cost.
- `brand` (string | null, optional)
- `score` (number | null, optional): CHECK24's own score of the product (Produktbewertung), out of 10.
- `seller` (string | null, optional)
- `options` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)
- `offer_count` (integer, optional)
- `reviews_url` (string | null, optional): The page's link to read the reviews, on another site.
- `score_label` (string | null, optional)
- `saving_label` (string | null, optional): The saving the page shows beside the price, in its words, for example "- 24% zum ⌀-Bestpreis auf CHECK24" (against the average best price of the last 90 days).
- `price_history` (array, optional): The price of each day, as the page's chart draws it.
- `short_assessment` (string | null, optional)
- `shipping_included` (number | null, optional): The shipping cost that price includes, in currency.

## FAQ

### What does "Get CHECK24 product" do?

Fetch one product of the CHECK24 price comparison (preisvergleich.check24.de, Germany) from its link or its id, as Search CHECK24 products returns them. CHECK24 compares the offers of shops: price is the offer the page shows first, seller names its shop, and offers lists every offer with its seller, price, shipping cost, delivery, condition, voucher code, return days and link. Most offers are bought at the shop; those with bought_on_check24 true are bought on CHECK24. Prices are totals in euros: they include the shipping cost, which shipping_included gives, so shipping_price is 0. Also returns the name, brand, pictures, saving against the average best price of the last 90 days when the page shows one, rating and review count, CHECK24's product score, technical details, the other versions of the product (color, size) with their ids, and the price history. A new product is shown first when there is one: pass condition to get the price of the used offers. A product that no shop sells now has a null price, no offers, and the page's words in availability. CHECK24 shows no struck price on this page, and names no delivery place: delivery is for Germany. Its reviews are on other sites. An unknown id fails with an error that says so. Texts are in German.

### How do I automatically get CHECK24 product on check24.de?

Ask an AI agent connected to Reduck to run reduck/check24.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/get-product

### Is there a check24.de API to get CHECK24 product?

You do not need one. "Get CHECK24 product" drives the real check24.de pages in a browser, so it works whether or not check24.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: condition.

### What does it return?

It returns id, url, name, brand, price, score, coupon, images, offers, rating, seller, options, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, unit_price, description, offer_count, reviews_url, score_label, availability, review_count, saving_label, price_history, shipping_price, short_assessment, shipping_included.

### Do I need to be logged in to check24.de?

No. It only uses pages of check24.de that are reachable without signing in.

### Does it change anything on check24.de, or only read data?

It only reads. It looks things up on check24.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/check24.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/check24.de/get-product
