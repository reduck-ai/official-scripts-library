# Get an Auchan Portugal product

Automatically get an Auchan Portugal product on auchan.pt. Read one product of Auchan Portugal (auchan.pt) from its product id or its link: name, brand, EAN, price in euros, price before the discount and discount badge when the page shows them, bottle deposit, price per unit, promotions with their conditions, availability, home delivery and pickup lines, pictures, description, characteristics, category path, rating, review count and the reviews the page lists first. Pass a Portuguese postcode as zipCode to read the product as sold by the store that delivers there; ships_to then names that store. Without one, the page is the online shop's general one and ships_to is null. A postcode Auchan does not deliver to, and an id or link the shop does not have, fail with a message that says so. The shop marks a product it cannot sell now with a greyed button and no words: available is then false and availability is null.

- Site: auchan.pt
- Address: `reduck/auchan.pt/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auchan.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auchan.pt/get-product
```

## Input

- `product` (string, required): The product id (for example 4039866, the id of a search result) or the link of its page on auchan.pt.
- `zipCode` (string, optional): A Portuguese postcode of 7 digits, such as 4000-322, for home delivery. The page then shows the catalogue and prices of the store that delivers there.

## Output

- `id` (string, required)
- `ean` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay without the coupon, in currency. For a product sold by weight, the price of a kilo (price_text says so). Null when the page shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its condition, for example "-15% APÓS ADICIONAR AO CARRINHO. Campanha exclusiva para membros Clube Auchan. Desconto aplicado após adicionar o produto ao carrinho." Several are separated by " | ". Gifts and credit offers are only in promotions. Null when the page shows none.
- `images` (array, required)
- `labels` (array, required): The picture labels of the page, such as an energy class.
- `pickup` (string | null, required): The store pickup line, as shown.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `deposit` (string | null, required): The bottle deposit added to the price, as shown ("+0,20 € Depósito").
- `reviews` (array | null, required): The reviews the page lists first (8 at most). Ratings with no text count in review_count and are not listed.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, as shown ("Receba em casa a 28/12/2026, se encomendar até às 12h.").
- `ships_to` (string | null, required): The place the header names once a postcode is set: home delivery and the store that serves it ("Entrega Em Casa Auchan Maia"). Null without a postcode.
- `available` (boolean | null, required): False when the page greys the product and its add button.
- `condition` (string | null, required): Null: the page states no condition.
- `attributes` (array, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The higher price the page shows beside the price: the recommended price (PVPR) or the earlier price. Null when it shows none.
- `price_text` (string | null, required)
- `promotions` (array, required): The offers the page lists under the price, such as a discount in the cart or a coupon.
- `unit_price` (string | null, required)
- `description` (string | null, required)
- `availability` (string | null, required): The store line of a product in stock, else its first delivery or pickup line, in the page's words. Null when the page shows none, and when the product is not available (see available).
- `review_count` (integer | null, required)
- `discount_label` (string | null, required): For example "-25% sobre PVPR".
- `shipping_price` (number | null, required): Null: a product page gives no delivery price, which depends on the whole order and its time slot.
- `list_price_text` (string | null, required)
- `promotion_period` (string | null, required)

## FAQ

### What does "Get an Auchan Portugal product" do?

Read one product of Auchan Portugal (auchan.pt) from its product id or its link: name, brand, EAN, price in euros, price before the discount and discount badge when the page shows them, bottle deposit, price per unit, promotions with their conditions, availability, home delivery and pickup lines, pictures, description, characteristics, category path, rating, review count and the reviews the page lists first. Pass a Portuguese postcode as zipCode to read the product as sold by the store that delivers there; ships_to then names that store. Without one, the page is the online shop's general one and ships_to is null. A postcode Auchan does not deliver to, and an id or link the shop does not have, fail with a message that says so. The shop marks a product it cannot sell now with a greyed button and no words: available is then false and availability is null.

### How do I automatically get an Auchan Portugal product on auchan.pt?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/get-product

### Is there a auchan.pt API to get an Auchan Portugal product?

You do not need one. "Get an Auchan Portugal product" drives the real auchan.pt pages in a browser, so it works whether or not auchan.pt offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, labels, pickup, rating, deposit, reviews, currency, delivery, ships_to, available, condition, attributes, breadcrumb, list_price, price_text, promotions, unit_price, description, availability, review_count, discount_label, shipping_price, list_price_text, promotion_period.

### Do I need to be logged in to auchan.pt?

No. It only uses pages of auchan.pt that are reachable without signing in.

### Does it change anything on auchan.pt, or only read data?

It only reads. It looks things up on auchan.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auchan.pt/get-product
