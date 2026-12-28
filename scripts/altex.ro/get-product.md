# Get Altex Romania product

Automatically get Altex Romania product on altex.ro. Read one altex.ro product from its link or its code (Cod produs), as Search Altex Romania products returns them: name, brand, price in lei, price before the discount with its badge, the producer's recommended price (PRP), monthly instalment, pictures, stock line, rating with its breakdown, the 5 newest reviews, seller, delivery and locker lines with their dates and costs, open-box units with their price, state and store, other sellers, options (colour, storage), specifications and description. The page gives its delivery line to a signed-out visitor for Bucharest only, which ships_to names; an out-of-stock product has no delivery line. price is the price of the new product: open-box prices are in resealed_offers. A product that does not exist fails with a not_found error.

- Site: altex.ro
- Address: `reduck/altex.ro/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altex.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altex.ro/get-product
```

## Input

- `sku` (string, optional): The product's code (Cod produs), for example SMTIP161UM.
- `url` (string, optional): The product's link on altex.ro, for example https://altex.ro/telefon-apple-iphone-16-5g-128gb-ultramarine/cpd/SMTIP161UM/. Give url or sku.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The reductions the page offers on a condition (Extra beneficii), each with its condition, for example "-20% extra in app: Oferta este valabila ... doar in aplicatia Altex." One a line. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line, for example Livrare: 28 Decembrie in Bucuresti - gratuit.
- `ships_to` (string | null, required): The place the delivery line names. Null when the page shows no delivery line.
- `condition` (string | null, required): Null: the page states no condition for the new product. resealed_offers gives that of each open-box unit.
- `availability` (string | null, required): The page's stock line: in stoc, expus in magazin, stoc epuizat, precomanda.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What home delivery adds to price, in lei: 0 when the page says gratuit. The page writes a paid one as a minimum (de la 14,90 lei).
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional): The 5 newest written reviews, those of the product's other colours and versions included, as the page shows them.
- `benefits` (array, optional): The promotions the page lists for the product, for example a discount in the app.
- `discount` (string | null, optional): The badge beside the struck-through price (-100 lei, -20%).
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `other_offers` (array, optional): The other sellers of the product on altex.ro.
- `specifications` (array, optional)
- `resealed_offers` (array, optional): The open-box units (Produse Resigilate).
- `delivery_options` (array, optional): Every delivery line, home and locker, in the page's order.
- `rating_breakdown` (object | null, optional): The count of ratings per number of stars; a number of stars with none is left out.
- `installment_price` (number | null, optional): The lowest monthly instalment, in lei. Null when the page shows none.
- `recommended_price` (number | null, optional): The producer's recommended price (PRP), when the page shows it.

## FAQ

### What does "Get Altex Romania product" do?

Read one altex.ro product from its link or its code (Cod produs), as Search Altex Romania products returns them: name, brand, price in lei, price before the discount with its badge, the producer's recommended price (PRP), monthly instalment, pictures, stock line, rating with its breakdown, the 5 newest reviews, seller, delivery and locker lines with their dates and costs, open-box units with their price, state and store, other sellers, options (colour, storage), specifications and description. The page gives its delivery line to a signed-out visitor for Bucharest only, which ships_to names; an out-of-stock product has no delivery line. price is the price of the new product: open-box prices are in resealed_offers. A product that does not exist fails with a not_found error.

### How do I automatically get Altex Romania product on altex.ro?

Ask an AI agent connected to Reduck to run reduck/altex.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/get-product

### Is there a altex.ro API to get Altex Romania product?

You do not need one. "Get Altex Romania product" drives the real altex.ro pages in a browser, so it works whether or not altex.ro offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns ean, sku, url, name, brand, price, coupon, images, rating, seller, options, reviews, benefits, currency, delivery, discount, ships_to, condition, breadcrumb, list_price, price_text, description, availability, other_offers, review_count, shipping_price, specifications, resealed_offers, delivery_options, rating_breakdown, installment_price, recommended_price.

### Do I need to be logged in to altex.ro?

No. It only uses pages of altex.ro that are reachable without signing in.

### Does it change anything on altex.ro, or only read data?

It only reads. It looks things up on altex.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altex.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altex.ro/get-product
