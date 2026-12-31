# Get Bricomarché product

Automatically get Bricomarché product on bricomarche.com. Read one product of Bricomarché France (bricomarche.com) from its link or its code (EAN), as Search Bricomarché products returns them: name, brand, price in euros, struck-through price, coupon (an offer for holders of the loyalty card, in the page's words), price per unit of measure, taxes included in the price, seller, stock line, pickup and home delivery options, delivery price, rating, review count and the reviews the page shows, pictures, characteristics, description and category path. Prices and stock of Bricomarché's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it. Without zipCode, the page shows the recommended price (price_is_recommended is true) and no store stock; products of partner sellers have one price for all. A link to a product that no longer exists fails with a not_found error, and so does a postcode with no store.

- Site: bricomarche.com
- Address: `reduck/bricomarche.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricomarche.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/get-product
```

## Input

- `product` (string, required): The link of the product's page (https://www.bricomarche.com/p/<name>/<code>), or its code alone, such as 3431541112025.
- `zipCode` (string, optional): A postcode of France, such as 69400: reads the price and the stock of the first store that the site's store picker lists for it. Leave out for the page as a visitor with no store sees it.

## Output

- `id` (string, required): The code of the product (EAN), which this script takes.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in euros, taxes included, without the coupon. Null when it shows none.
- `badges` (array, optional): The other labels on the picture, such as EXCLU BRICOMARCHE.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words: an advantage for holders of the loyalty card (Avantage 25%). Null when the page shows none.
- `images` (array, optional): The pictures of the gallery, main one first.
- `rating` (number | null, optional): Average rating out of 5. Null when no one rated it.
- `seller` (string | null, optional): Bricomarché, or the partner that sells the product.
- `options` (array, optional): Each way to get the product that the page shows, pickup in the store included.
- `reviews` (array, optional): The reviews the page shows first, the latest ones, at most 5.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line with its cost, in the page's words. Null when the product is only for pickup in a store.
- `ships_to` (string | null, optional): The store chosen for zipCode. Null when none is chosen.
- `condition` (string | null, optional): Null: the page states no condition.
- `categories` (array, optional)
- `list_price` (number | null, optional): The price struck through beside the price, in euros. Null when there is none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the option the page selects, in its words: 13 en stock, En stock selon magasin, or the line that says the store has none left.
- `review_count` (integer | null, optional)
- `price_details` (array, optional): Taxes that the price includes, in the page's words, such as the eco-participation.
- `seller_rating` (number | null, optional): The rating of a partner seller, out of 5.
- `price_per_unit` (string | null, optional): The price per unit of measure, in the page's words (Soit 21€36 / m²). Null when there is none.
- `shipping_price` (number | null, optional): What home delivery adds to the price, in euros: 0 when the page says it is included. Null when the page offers no home delivery.
- `characteristics` (array, optional)
- `discount_percent` (number | null, optional): The discount the page shows, in percent. Null when there is none.
- `has_other_models` (boolean, optional): True when the page offers the product in other sizes, colours or models.
- `price_is_recommended` (boolean, optional): True when the page writes the price as a recommended one (Prix conseillé): each store sets its own. The page does so when no store is chosen, or when the chosen store does not have the product.

## FAQ

### What does "Get Bricomarché product" do?

Read one product of Bricomarché France (bricomarche.com) from its link or its code (EAN), as Search Bricomarché products returns them: name, brand, price in euros, struck-through price, coupon (an offer for holders of the loyalty card, in the page's words), price per unit of measure, taxes included in the price, seller, stock line, pickup and home delivery options, delivery price, rating, review count and the reviews the page shows, pictures, characteristics, description and category path. Prices and stock of Bricomarché's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it. Without zipCode, the page shows the recommended price (price_is_recommended is true) and no store stock; products of partner sellers have one price for all. A link to a product that no longer exists fails with a not_found error, and so does a postcode with no store.

### How do I automatically get Bricomarché product on bricomarche.com?

Ask an AI agent connected to Reduck to run reduck/bricomarche.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/get-product

### Is there a bricomarche.com API to get Bricomarché product?

You do not need one. "Get Bricomarché product" drives the real bricomarche.com pages in a browser, so it works whether or not bricomarche.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, seller, options, reviews, currency, delivery, ships_to, condition, categories, list_price, description, availability, review_count, price_details, seller_rating, price_per_unit, shipping_price, characteristics, discount_percent, has_other_models, price_is_recommended.

### Do I need to be logged in to bricomarche.com?

No. It only uses pages of bricomarche.com that are reachable without signing in.

### Does it change anything on bricomarche.com, or only read data?

It only reads. It looks things up on bricomarche.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricomarche.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricomarche.com/get-product
