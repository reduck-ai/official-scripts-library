# Get GEMO product

Automatically get GEMO product on gemo.fr. Read one product page of GEMO (gemo.fr, French shoe and clothing store), from its url or its product_id (the reference, for example GEMO_50187712). Returns its name, colour, brand when the page shows its logo, price in euros, struck-through price and discount badge when it is reduced, pictures, stock line, delivery line and delivery price, the colours (each with its own page) and sizes with what is in stock, description, characteristics, materials and care, rating, its breakdown and up to 20 recent reviews. The page gives a stock line for a size only: pass size to select one, as sizes names it; a product with a single size, and one sold out in every size, gets it without size. Otherwise availability is the delivery line. shipping_price is the pickup-point price that the page lists first, and null when the product costs enough for the free delivery that the page announces. ships_to is the area the delivery line names (France métropolitaine). A product that is gone, an unknown reference and an unknown size are refused with an error that says so. Texts are in French.

- Site: gemo.fr
- Address: `reduck/gemo.fr/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gemo.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gemo.fr/get-product
```

## Input

- `url` (string, optional): The product page, for example the url of a search result. Give url or product_id.
- `size` (string, optional): A size to select, as sizes names it (for example 38): price, availability and delivery are then those of this size.
- `product_id` (string, optional): The GEMO reference, for example GEMO_50187712 or 50187712. Faster with url.

## Output

- `url` (string, required)
- `care` (array, required)
- `name` (string, required): The title of the page, which ends with the colour.
- `brand` (string | null, required): The brand whose logo the page shows; null when it shows none (GEMO's own products).
- `color` (string | null, required)
- `price` (number | null, required): The price now, with VAT, in euros.
- `sizes` (array, required)
- `colors` (array, required): The colours of the product, each a product page of its own.
- `images` (array, required): The gallery, main picture first.
- `labels` (array, required): The other badges beside the price (for example Dernière chance).
- `pickup` (string | null, required): The line on pickup in a store.
- `rating` (number | null, required): Average rating out of 5, to one decimal, as the reviews of the page show it; null when nobody rated it.
- `reviews` (array | null, required): The most recent reviews, up to 20. Null when the reviews did not load.
- `currency` (string | null, required): EUR; null when the page shows no price.
- `delivery` (string | null, required): The delivery line, in the page's words.
- `ships_to` (string | null, required): The area the delivery line names.
- `condition` (string | null, required): Null: GEMO sells new products and the page states no condition.
- `materials` (array, required): Empty when the page shows them as pictograms only.
- `reference` (string | null, required): The reference the page shows (Réf.).
- `breadcrumb` (array, required)
- `highlights` (array, required): Les plus produit.
- `list_price` (number | null, required): The struck-through price; null when the page shows none.
- `price_text` (string | null, required): As the page writes it, for example À partir de 6€49 when it depends on the size.
- `product_id` (string, required): As in the product URL.
- `rating_max` (integer, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the selected size (Disponible, Bientôt en rupture, Indisponible), else the first delivery or pickup line.
- `review_count` (integer | null, required)
- `selected_size` (string | null, required)
- `discount_label` (string | null, required): As the page writes it (for example -50% or PROMO).
- `shipping_price` (number | null, required): The first delivery price the page lists (pickup point), in euros; null when the free-delivery threshold it states applies.
- `characteristics` (array, required)
- `rating_breakdown` (object | null, required): The number of reviews for each number of stars.
- `shipping_options` (array, required): The delivery tab of the page.

## FAQ

### What does "Get GEMO product" do?

Read one product page of GEMO (gemo.fr, French shoe and clothing store), from its url or its product_id (the reference, for example GEMO_50187712). Returns its name, colour, brand when the page shows its logo, price in euros, struck-through price and discount badge when it is reduced, pictures, stock line, delivery line and delivery price, the colours (each with its own page) and sizes with what is in stock, description, characteristics, materials and care, rating, its breakdown and up to 20 recent reviews. The page gives a stock line for a size only: pass size to select one, as sizes names it; a product with a single size, and one sold out in every size, gets it without size. Otherwise availability is the delivery line. shipping_price is the pickup-point price that the page lists first, and null when the product costs enough for the free delivery that the page announces. ships_to is the area the delivery line names (France métropolitaine). A product that is gone, an unknown reference and an unknown size are refused with an error that says so. Texts are in French.

### How do I automatically get GEMO product on gemo.fr?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/get-product

### Is there a gemo.fr API to get GEMO product?

You do not need one. "Get GEMO product" drives the real gemo.fr pages in a browser, so it works whether or not gemo.fr offers an API for this.

### What information do I need to provide?

Optional: url, size, product_id.

### What does it return?

It returns url, care, name, brand, color, price, sizes, colors, images, labels, pickup, rating, reviews, currency, delivery, ships_to, condition, materials, reference, breadcrumb, highlights, list_price, price_text, product_id, rating_max, description, availability, review_count, selected_size, discount_label, shipping_price, characteristics, rating_breakdown, shipping_options.

### Do I need to be logged in to gemo.fr?

No. It only uses pages of gemo.fr that are reachable without signing in.

### Does it change anything on gemo.fr, or only read data?

It only reads. It looks things up on gemo.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gemo.fr/get-product
