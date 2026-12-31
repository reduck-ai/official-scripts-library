# Get boohoo product

Automatically get boohoo product on boohoo.com. Read one product of boohoo.com from its product id or product page link: name, brand, price, price before a reduction, discount, promo code offer, stock line, delivery options with their price, pictures, description, features, attributes, category path, the partner shop that sells it, and every size and colour with its price and stock. delivery and shipping_price are those of the first delivery option the page lists; delivery_options gives them all. The page of a colour is read with a link that names it (?colour=olive). boohoo shows no customer ratings. An id or link that boohoo does not know fails with a message that says so, and so does one that boohoo sends to another product. country picks the store of that country, with its own price, currency and delivery.

- Site: boohoo.com
- Address: `reduck/boohoo.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boohoo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boohoo.com/get-product
```

## Input

- `product` (string, required): boohoo product id (for example HZZ62146, the id of Search boohoo products) or a boohoo.com product page link.
- `country` (string, optional): Country to shop in and ship to, as a two-letter code (US, IE, FR, DE), as the site's country picker sets it: the store, price, currency and delivery of that country. Countries with no store of their own get the Rest of World store, in euros. Without it, the store of the link, else the UK store.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price to pay without the coupon, as the page shows it. variants gives the price of each size.
- `badges` (array, optional): The labels of the product, for example Next Day Delivery.
- `colour` (string | null, optional): The colour the page shows.
- `coupon` (string | null, optional): The offer line beside the price, as the page writes it, for example Extra 15% Off, With Code: 15EXTRA. Several are separated by |. Null when the page shows none.
- `images` (array, optional): The pictures of the colour the page shows.
- `rating` (number | null, optional): Null: boohoo shows no rating.
- `colours` (array, optional)
- `returns` (string | null, optional)
- `sold_by` (string | null, optional): The partner shop that sells and ships the product. Null for a product of boohoo.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first delivery option of the page, in its words, with its cost and date.
- `features` (array, optional): The At a Glance list of the page.
- `in_stock` (boolean, optional): True when a size of the colour shown is in stock.
- `ships_to` (string | null, optional): The country of the store, as the site's country picker names it (United Kingdom, United States, Rest of World).
- `variants` (array, optional): Every size in every colour.
- `condition` (string | null, optional): Null: the page states no condition.
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, as it writes it (Only 1 left in stock), else its first delivery line. Null when it shows neither.
- `review_count` (integer | null, optional): Null: boohoo shows no reviews.
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): What the first delivery option adds to price.
- `delivery_methods` (array, optional): The delivery methods of the store that the delivery panel of the page lists, with their usual price and time. The page says that some are not available for the products of a partner shop: delivery_options gives those of this product.
- `delivery_options` (array, optional): The delivery options the page offers for this product, in its order: the first is delivery.
- `details_and_care` (string | null, optional)

## FAQ

### What does "Get boohoo product" do?

Read one product of boohoo.com from its product id or product page link: name, brand, price, price before a reduction, discount, promo code offer, stock line, delivery options with their price, pictures, description, features, attributes, category path, the partner shop that sells it, and every size and colour with its price and stock. delivery and shipping_price are those of the first delivery option the page lists; delivery_options gives them all. The page of a colour is read with a link that names it (?colour=olive). boohoo shows no customer ratings. An id or link that boohoo does not know fails with a message that says so, and so does one that boohoo sends to another product. country picks the store of that country, with its own price, currency and delivery.

### How do I automatically get boohoo product on boohoo.com?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/get-product

### Is there a boohoo.com API to get boohoo product?

You do not need one. "Get boohoo product" drives the real boohoo.com pages in a browser, so it works whether or not boohoo.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, name, brand, price, badges, colour, coupon, images, rating, colours, returns, sold_by, currency, delivery, features, in_stock, ships_to, variants, condition, attributes, breadcrumb, list_price, price_text, description, availability, review_count, discount_label, shipping_price, delivery_methods, delivery_options, details_and_care.

### Do I need to be logged in to boohoo.com?

No. It only uses pages of boohoo.com that are reachable without signing in.

### Does it change anything on boohoo.com, or only read data?

It only reads. It looks things up on boohoo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boohoo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boohoo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boohoo.com/get-product
