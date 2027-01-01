# Get Bijou Brigitte product

Automatically get Bijou Brigitte product on bijou-brigitte.com. Get one product of the jewellery and accessories shop Bijou Brigitte, from its link or its article number: name, price, struck-through price, currency, stock line, delivery time and cost, pickup and return terms, pictures, choices such as the ring size with those sold out, description, materials, rating and reviews. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland, each with its own language, prices and delivery. zipCode adds the shops near that postcode, and if each has the product. A product the shop no longer sells is refused with an error, also when its link leads to a category or to another product.

- Site: bijou-brigitte.com
- Address: `reduck/bijou-brigitte.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bijou-brigitte.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/get-product
```

## Input

- `id` (string, optional): Article number, for example 919033640, or 142570505.1 for one size of a ring. Give url or id.
- `url` (string, optional): Link of the product's page on bijou-brigitte.com. Give url or id.
- `country` (string, optional): Country code of the store to use, from the shop's country picker: DE (default), AT, ES, FR, IT, NL or PL. Each store has its own language, prices and delivery. Without it, the store of url.
- `zipCode` (string, optional): A postcode of the store's country: returns in pickup_stores the shops near it, and if each has the product. The online price and delivery are the same in the whole country.

## Output

- `id` (string, required): Article number of the product the page shows.
- `url` (string, required)
- `gtin` (string | null, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay, in currency. Null when the page shows none.
- `badges` (array, required): Labels on the picture, for example "Sale" or "Online Exclusive**" (not sold in shops).
- `coupon` (string | null, required): Null: the shop shows no coupon on a product.
- `images` (array, required): The pictures of the page's gallery, main one first. Empty when it shows none.
- `pickup` (string | null, required): The page's line on pickup in a shop.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `options` (array, required): What the page lets the shopper choose, for example the ring size. Empty when nothing.
- `reviews` (array, required): The reviews on the page. Empty when no one reviewed it.
- `currency` (string | null, required): ISO 4217 code: EUR, or PLN in Poland. Null when price is null.
- `delivery` (string | null, required): Delivery time, cost and the order value for free delivery, in the page's words.
- `in_stock` (boolean | null, required): Whether the shop's data says the product can be ordered online now.
- `ships_to` (string | null, required): The country of the store, as the page names it ("Deutschland").
- `condition` (string | null, required): Null: the shop states no condition.
- `attributes` (array, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price before the discount. Null when the page strikes none.
- `price_note` (string | null, required): What the page writes beside the price: tax, delivery, a base price. Null when nothing.
- `price_text` (string | null, required): The price in the page's words.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line in the page's words ("Sofort versandbereit - Lieferzeit 2 - 3 Werktage"). Null when the page shows none.
- `review_count` (integer | null, required): The number of reviews.
- `pickup_stores` (array, required): The shops near zipCode, closest first. Empty without zipCode.
- `return_policy` (string | null, required)
- `shipping_price` (number | null, required): What delivery adds to price, in currency: the page's delivery cost, or 0 when price alone reaches the order value from which the page says delivery is free.

## FAQ

### What does "Get Bijou Brigitte product" do?

Get one product of the jewellery and accessories shop Bijou Brigitte, from its link or its article number: name, price, struck-through price, currency, stock line, delivery time and cost, pickup and return terms, pictures, choices such as the ring size with those sold out, description, materials, rating and reviews. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland, each with its own language, prices and delivery. zipCode adds the shops near that postcode, and if each has the product. A product the shop no longer sells is refused with an error, also when its link leads to a category or to another product.

### How do I automatically get Bijou Brigitte product on bijou-brigitte.com?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/get-product

### Is there a bijou-brigitte.com API to get Bijou Brigitte product?

You do not need one. "Get Bijou Brigitte product" drives the real bijou-brigitte.com pages in a browser, so it works whether or not bijou-brigitte.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, gtin, name, brand, price, badges, coupon, images, pickup, rating, options, reviews, currency, delivery, in_stock, ships_to, condition, attributes, breadcrumb, list_price, price_note, price_text, description, availability, review_count, pickup_stores, return_policy, shipping_price.

### Do I need to be logged in to bijou-brigitte.com?

No. It only uses pages of bijou-brigitte.com that are reachable without signing in.

### Does it change anything on bijou-brigitte.com, or only read data?

It only reads. It looks things up on bijou-brigitte.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bijou-brigitte.com/get-product
