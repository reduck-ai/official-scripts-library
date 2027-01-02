# Get Aosom France product

Automatically get Aosom France product on aosom.fr. Read one product of Aosom France (aosom.fr: furniture, garden, sport, toys, pets) from its link or its id, as Search Aosom France products and List Aosom France deals return them. Returns its name, reference, brand, price in euros, the struck-through price and discount, the coupon to type with what it saves (never taken off price), the promotions it is in with their end, badges, pictures, stock line, delivery line with its dates and price, who ships it, rating, number of reviews and the reviews of the page, the other colours or models, features, dimensions, attributes, description and return terms. Delivery is for France; country sets Monaco, Belgium or Luxembourg, the others the shop offers, and ships_to names the place. A product out of stock has in_stock false and no stock line, delivery or place, as on its page. A product that the shop does not have fails with cause not_found, and a link that leads to another product with cause other_product. Texts are in French.

- Site: aosom.fr
- Address: `reduck/aosom.fr/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aosom.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aosom.fr/get-product
```

## Input

- `id` (string, optional): The id of a product (the id of a search or deals item), for example "280M13H5PIG01". Give url or id.
- `url` (string, optional): The link of a product page (the url of a search or deals item). Give url or id.
- `country` (string, optional): Country of delivery, by its code: FR (the default), MC, BE or LU. Another one is refused.

## Output

- `id` (string, required)
- `sku` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon.
- `coupon` (string | null, required): What to do to pay less than price, in the shop's words: a code to type with what it saves, or a promotion with its condition. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `reviews` (array | null, required): The first 10 reviews, which the page shows. Empty when there is none, null when they did not load.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `in_stock` (boolean, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the page states none.
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none.
- `availability` (string | null, required): The stock line of the page, for example En stock. Null for a product out of stock: the page then shows only a button to be told when it is back.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the delivery of the delivery line, 0 when it is free.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `option` (string | null, optional): The colour and size of this product, as the page writes them.
- `ranking` (string | null, optional)
- `returns` (array, optional)
- `discount` (string | null, optional)
- `variants` (array, optional): The colours or models of the product, this one included. Each is a product of its own, with its own price.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `dimensions` (object, optional)
- `highlights` (array, optional)
- `promotions` (array, optional): The promotions that the page links to for this product, those already in price included.
- `shipped_by` (string | null, optional): Who ships the product, in the shop's words: Aosom in a country, or a partner.
- `coupon_code` (string | null, optional)
- `description` (string | null, optional)
- `delivery_options` (array, optional): Every delivery line of the page, the one of delivery first.
- `eco_contribution` (string | null, optional): The part of price that is the recycling fee, in the shop's words.

## FAQ

### What does "Get Aosom France product" do?

Read one product of Aosom France (aosom.fr: furniture, garden, sport, toys, pets) from its link or its id, as Search Aosom France products and List Aosom France deals return them. Returns its name, reference, brand, price in euros, the struck-through price and discount, the coupon to type with what it saves (never taken off price), the promotions it is in with their end, badges, pictures, stock line, delivery line with its dates and price, who ships it, rating, number of reviews and the reviews of the page, the other colours or models, features, dimensions, attributes, description and return terms. Delivery is for France; country sets Monaco, Belgium or Luxembourg, the others the shop offers, and ships_to names the place. A product out of stock has in_stock false and no stock line, delivery or place, as on its page. A product that the shop does not have fails with cause not_found, and a link that leads to another product with cause other_product. Texts are in French.

### How do I automatically get Aosom France product on aosom.fr?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/get-product

### Is there a aosom.fr API to get Aosom France product?

You do not need one. "Get Aosom France product" drives the real aosom.fr pages in a browser, so it works whether or not aosom.fr offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, sku, url, name, brand, price, badges, coupon, images, option, rating, ranking, returns, reviews, currency, delivery, discount, in_stock, ships_to, variants, condition, attributes, breadcrumb, dimensions, highlights, list_price, promotions, shipped_by, coupon_code, description, availability, review_count, shipping_price, delivery_options, eco_contribution.

### Do I need to be logged in to aosom.fr?

No. It only uses pages of aosom.fr that are reachable without signing in.

### Does it change anything on aosom.fr, or only read data?

It only reads. It looks things up on aosom.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aosom.fr/get-product
