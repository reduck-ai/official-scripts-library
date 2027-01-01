# Get Brico Cash product

Automatically get Brico Cash product on bricocash.fr. Read one product of Brico Cash France (bricocash.fr) from its link or its code (EAN), as Search Brico Cash products returns them: name, brand, price in euros, struck-through price, coupon (an offer with a condition, in the page's words), conditions of the offer, price per unit of measure, taxes included in the price, seller, stock line, pickup and home delivery options, delivery price, rating, review count and the reviews the page shows, pictures, characteristics, description and category path. Prices and stock of Brico Cash's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it. Without zipCode, the page shows the recommended price (price_is_recommended is true) and no store stock; products of partner sellers have one price for all. A link to a product that no longer exists fails with a not_found error, and so does a postcode with no store.

- Site: bricocash.fr
- Address: `reduck/bricocash.fr/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricocash.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/get-product
```

## Input

- `product` (string, required): The link of the product's page (https://www.bricocash.fr/p/<name>/<code>), or its code alone, such as 3999991691243.
- `zipCode` (string, optional): A postcode of France, such as 01000: reads the price and the stock of the first store that the site's store picker lists for it. Leave out for the page as a visitor with no store sees it.

## Output

- `id` (string, required): The code of the product (EAN), which this script takes.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in euros, taxes included, without the coupon. Null when it shows none.
- `badges` (array, optional): The other labels on the picture, such as 1ER PRIX.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words: an advantage for holders of the loyalty card, or a refund offer. Null when the page shows none.
- `images` (array, optional): The pictures of the gallery, main one first.
- `rating` (number | null, optional): Average rating out of 5. Null when no one rated it.
- `seller` (string | null, optional): Brico Cash, or the partner that sells the product.
- `options` (array, optional): Each way to get the product that the page shows, pickup in the store included.
- `reviews` (array, optional): The reviews the page shows first, the latest ones.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line with its cost, in the page's words. Null when the product is only for pickup in a store.
- `ships_to` (string | null, optional): The store chosen for zipCode. Null when none is chosen.
- `condition` (string | null, optional): Null: the page states no condition.
- `categories` (array, optional)
- `list_price` (number | null, optional): The price struck through beside the price, in euros. Null when there is none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the option the page selects, in its words: 17 en stock, En stock selon dépôt, or the line that says the store has none left.
- `review_count` (integer | null, optional)
- `price_details` (array, optional): Taxes that the price includes, in the page's words, such as the eco-participation.
- `seller_rating` (number | null, optional): The rating of a partner seller, out of 5.
- `price_per_unit` (string | null, optional): The price per unit of measure, in the page's words (Soit 16€95 / m²). Null when there is none.
- `shipping_price` (number | null, optional): What home delivery adds to the price, in euros: 0 when the page says it is included. Null when the page offers no home delivery.
- `characteristics` (array, optional)
- `discount_percent` (number | null, optional): The discount the page shows, in percent. Null when there is none.
- `has_other_models` (boolean, optional): True when the page offers the product in other sizes, colours or models.
- `offer_conditions` (string | null, optional): The conditions of the offer that the page shows beside the price, in its words (Quantité limitée, dates). Null when it shows none.
- `price_is_recommended` (boolean, optional): True when the page writes the price as a recommended one (Prix conseillé): each store sets its own. The page does so when no store is chosen, or when the chosen store does not have the product.

## FAQ

### What does "Get Brico Cash product" do?

Read one product of Brico Cash France (bricocash.fr) from its link or its code (EAN), as Search Brico Cash products returns them: name, brand, price in euros, struck-through price, coupon (an offer with a condition, in the page's words), conditions of the offer, price per unit of measure, taxes included in the price, seller, stock line, pickup and home delivery options, delivery price, rating, review count and the reviews the page shows, pictures, characteristics, description and category path. Prices and stock of Brico Cash's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it. Without zipCode, the page shows the recommended price (price_is_recommended is true) and no store stock; products of partner sellers have one price for all. A link to a product that no longer exists fails with a not_found error, and so does a postcode with no store.

### How do I automatically get Brico Cash product on bricocash.fr?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/get-product

### Is there a bricocash.fr API to get Brico Cash product?

You do not need one. "Get Brico Cash product" drives the real bricocash.fr pages in a browser, so it works whether or not bricocash.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, seller, options, reviews, currency, delivery, ships_to, condition, categories, list_price, description, availability, review_count, price_details, seller_rating, price_per_unit, shipping_price, characteristics, discount_percent, has_other_models, offer_conditions, price_is_recommended.

### Do I need to be logged in to bricocash.fr?

No. It only uses pages of bricocash.fr that are reachable without signing in.

### Does it change anything on bricocash.fr, or only read data?

It only reads. It looks things up on bricocash.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricocash.fr/get-product
