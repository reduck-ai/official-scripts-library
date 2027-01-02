# Get Darty product

Automatically get Darty product on darty.com. Get one Darty.com product with its price in euros, availability, sellers and technical characteristics.

- Site: darty.com
- Address: `reduck/darty.com/get-product`
- Updated: 2026-12-28 (v12)
- Author: Reduck AI (reduck)

## About

Give it the product code that Search Darty products returns. Use it to check a price, compare products or read the full specifications. You get the title, brand, barcode, prices, rating, reviews count, availability, seller, shipping price, category, images and description. An unknown id fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/darty.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product
```

## Input

- `id` (string, required): Darty product code as Search Darty products returns it: digits for a Darty product (for example 8194050), MC and digits for a marketplace product (for example MC351136810).
- `zipCode` (string, optional): A French postcode to deliver to (for example 13001). Darty then shows its delivery lines, stock and prices for that place. Without it, the site's default place.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros, without the coupon. Null when the page shows none, as for a sold-out product.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in French as Darty writes it, with its condition: a refund by the brand (30€ remboursés - *Sous condition de confirmation de votre dossier) or a discount for subscribers of Darty Max (300€ de remise pour les abonnés Darty Max* - its terms and dates). Several are joined with " | ". price never includes it. Null when the page shows none.
- `images` (array, required)
- `offers` (array, required): Every offer the page lists for the product, as Darty writes it: those of coupon, and those that do not lower the price of this product alone (a bundle, a gift, a trial of a partner). Empty when it lists none.
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `ships_to` (string | null, required): The place the page delivers to, as its header writes it, for example Livré à Marseille (13001). Every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, required): The state the page shows for the offer of price, in French, for example Neuf or Reconditionné - Parfait. Null when it shows none, as for most offers Darty sells itself. The states of the other sellers' offers are not its condition.
- `attributes` (array, required): Technical characteristics, in page order. Several values of one characteristic are joined with commas.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): Whether and when the offer can be had, in French: the first line of the buy box for an option that can be had, home delivery or store pickup (Livré dès demain, En stock dans plus de 20 magasins). When no option can be had, the first line (Retrait indisponible à proximité de PARIS). When the product is sold out, the title of its box (Bientôt de retour en stock). Null when the page shows none of these. Never a button's words.
- `requested_id` (string, required)
- `review_count` (integer | null, required): Number of reviews shown beside the rating, null when the page shows none.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional): Seller of the offer shown, DARTY for Darty itself.
- `category` (string | null, optional)
- `delivery` (string | null, optional): The first home delivery line of the buy box, in French as Darty writes it, with the price and conditions written beside it, joined with " - ": Livré dès le 18/12 - 4,99 €, LIVRAISON GRATUITE - Livré dès le 26/12 (Darty also writes it Livré dès le 26/12 - GRATUIT), or Livré dès le 24/12 - Installé et mis en service - 39 €. Null when the page shows none, as for a product sold in stores only. Store pickup is in delivery_options.
- `image_url` (string | null, optional)
- `description` (string | null, optional)
- `seller_count` (integer | null, optional): Number of sellers that offer this product.
- `shipping_price` (number | null, optional): The price of the first home delivery option the page shows, in euros: 0 when the page says it is free. Null when the page shows no delivery price, as for a product sold in stores only or sold out. The page can show a price with no delivery date: delivery is then null.
- `delivery_options` (array, optional): Every delivery line of the buy box, home delivery then store pickup, as Darty writes it, for example Livré dès demain and En stock dans plus de 20 magasins. Empty when the page shows none.
- `product_condition` (string | null, optional): Darty's code for the condition, for example neuf.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or InStoreOnly.

## FAQ

### What does "Get Darty product" do?

Fetch one Darty.com product page by its id (the product code that Search Darty products returns, for example 8194050). Returns name, brand, barcode number, price, coupon, offers and struck-through list_price in euros, rating, review_count, availability, delivery, delivery_options, condition, seller, the number of sellers, shipping price, category, breadcrumb, images, description and the technical characteristics. coupon is what lowers the price on a condition, in the page's words (a refund by the brand, a discount for Darty Max subscribers), never taken off price; offers lists every offer of the page, bundles and gifts included. delivery is the home delivery line in the page's words, with its price; availability is the first delivery line of an option that can be had, home delivery or store pickup, or the stock line of a sold-out product; delivery_options holds every delivery line. An unknown id fails with an error that says so.

### How do I automatically get Darty product on darty.com?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product

### Is there a darty.com API to get Darty product?

You do not need one. "Get Darty product" drives the real darty.com pages in a browser, so it works whether or not darty.com offers an API for this.

### What information do I need to provide?

Required: id. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, offers, rating, seller, category, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, seller_count, shipping_price, delivery_options, product_condition, schema_availability.

### Do I need to be logged in to darty.com?

No. It only uses pages of darty.com that are reachable without signing in.

### Does it change anything on darty.com, or only read data?

It only reads. It looks things up on darty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/darty.com/get-product
