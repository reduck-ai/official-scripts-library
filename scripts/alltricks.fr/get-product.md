# Get Alltricks product

Automatically get Alltricks product on alltricks.fr. Fetch one product page of Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros) from its link, as Search Alltricks products and List Alltricks deals return it. Returns the name, brand, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code to type with its conditions in coupon, badges, every picture of the gallery, videos, rating and review count, the stock line, the delivery line with its price, the seller and the condition of a refurbished item. options lists the sizes, each with its own price, stock, delivery line and seller: when they differ in price, price is the lowest one, shown as "Dès", and seller is null when the page names the seller only once a size is chosen. Also returns the other colours with their links, the refurbished offers of the same product with their condition, seller and price, the stock of each Alltricks store when the page gives it, the category path, the description, the specifications, the number of ratings for each star, and the first reviews of the page (null when the review service does not answer). A product out of stock keeps its price and says so in availability. The site has no postcode or country picker for delivery, so ships_to is null. A link to a product that is gone, or that is not a product page, is refused with an error that says so. Texts are in French, reviews in the language of their author.

- Site: alltricks.fr
- Address: `reduck/alltricks.fr/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alltricks.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/get-product
```

## Input

- `url` (string, required): The product's link on alltricks.fr, for example https://www.alltricks.fr/F-11915-compteurs-velo/P-2296317-compteur_gps_garmin_edge_explore_2

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first, without the promo code of coupon. The lowest one when sizes differ in price.
- `coupon` (string | null, required): The promo code to type to pay less than price, what it saves and its conditions, in the page's words. Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `options` (array, required): The sizes of the product. Empty when it has none.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example "Livraison dès samedi à partir de 0,99 €". Null when the page shows none.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): "Reconditionné" for a refurbished item. Null when the page states none.
- `list_price` (number | null, required): The price the page crosses out beside price. Null when it crosses none out.
- `availability` (string | null, required): The stock line of the page ("En stock", "Vite plus que 2 en stock !", "Produit indisponible"), else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The lowest price of that delivery, in euros. Null when the line gives no price.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `colors` (array, optional): The colours of the product, each on a page of its own. Empty when it has one.
- `seller` (string | null, optional): Alltricks or a partner shop. Null when the page names it only once a size is chosen: options gives the seller of each size.
- `stores` (array, optional): The stock of each Alltricks store, for the size the page opens on. Empty when the page lists none.
- `videos` (array, optional)
- `eco_tax` (string | null, optional): The eco-participation line. The price includes it.
- `reviews` (array | null, optional): The first reviews of the page, 8 at most, in its order. Null when the review service does not answer.
- `discount` (string | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional): The price in the page's words, for example "Dès 123,00 €".
- `description` (string | null, optional)
- `option_name` (string | null, optional): What the sizes are called, for example "Pointure".
- `installments` (string | null, optional): The payment in several times that the page selects.
- `seller_rating` (string | null, optional)
- `specifications` (array, optional)
- `rating_breakdown` (array | null, optional): The number of ratings for each star. Null when the review service does not answer.
- `recommended_price` (number | null, optional): The manufacturer's recommended price ("Prix conseillé"), which the page shows without crossing it out.
- `refurbished_offers` (array, optional)
- `recommended_price_text` (string | null, optional)

## FAQ

### What does "Get Alltricks product" do?

Fetch one product page of Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros) from its link, as Search Alltricks products and List Alltricks deals return it. Returns the name, brand, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code to type with its conditions in coupon, badges, every picture of the gallery, videos, rating and review count, the stock line, the delivery line with its price, the seller and the condition of a refurbished item. options lists the sizes, each with its own price, stock, delivery line and seller: when they differ in price, price is the lowest one, shown as "Dès", and seller is null when the page names the seller only once a size is chosen. Also returns the other colours with their links, the refurbished offers of the same product with their condition, seller and price, the stock of each Alltricks store when the page gives it, the category path, the description, the specifications, the number of ratings for each star, and the first reviews of the page (null when the review service does not answer). A product out of stock keeps its price and says so in availability. The site has no postcode or country picker for delivery, so ships_to is null. A link to a product that is gone, or that is not a product page, is refused with an error that says so. Texts are in French, reviews in the language of their author.

### How do I automatically get Alltricks product on alltricks.fr?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/get-product

### Is there a alltricks.fr API to get Alltricks product?

You do not need one. "Get Alltricks product" drives the real alltricks.fr pages in a browser, so it works whether or not alltricks.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, badges, colors, coupon, images, rating, seller, stores, videos, eco_tax, options, reviews, currency, delivery, discount, ships_to, condition, breadcrumb, list_price, price_text, description, option_name, availability, installments, review_count, seller_rating, shipping_price, specifications, rating_breakdown, recommended_price, refurbished_offers, recommended_price_text.

### Do I need to be logged in to alltricks.fr?

No. It only uses pages of alltricks.fr that are reachable without signing in.

### Does it change anything on alltricks.fr, or only read data?

It only reads. It looks things up on alltricks.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alltricks.fr/get-product
