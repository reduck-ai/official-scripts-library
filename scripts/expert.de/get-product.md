# Get expert.de product

Automatically get expert.de product on expert.de. Reads one product of expert.de, the German electronics shop, from its URL or its webcode. Returns its name, brand, EAN, category path, online price in EUR, the price before a discount (the manufacturer's recommended price) and any promotion or cashback, availability, online stock, the delivery line with its dates and cost, shipping price, condition (Aussteller for a display item), badges, pictures, key features, description, technical data, variants with their price, documents, the rating with its count and breakdown, and the reviews the reviews section shows first. A product with no rating returns rating null and reviews empty; a product sold on request only returns price null.

- Site: expert.de
- Address: `reduck/expert.de/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product
```

## Input

- `url` (string, optional): The page of an expert.de product, as search-products or list_deals return it (…/<webcode>-<name>.html). Give url or webcode.
- `webcode` (string, optional): The expert webcode of the product (the number at the start of its URL, also on its page), for example 12940237730. Give url or webcode.

## Output

- `url` (string, required): The page of the product read.
- `name` (string, required)
- `price` (number | null, required): The online price, gross, in currency. Null when the page shows no price (the product is sold on request only).
- `badges` (array, required): The labels the page shows on the product picture, for example Versandkostenfrei.
- `images` (array, required): Every picture of the gallery, full size, main picture first.
- `options` (array, required): The variant picker of the page: each dimension (for example Farbvariante) with its values. Empty when the product has no variants.
- `reviews` (array, required): The reviews the reviews section of the page shows first, in its order (most relevant first).
- `webcode` (string, required): The expert webcode of the product.
- `currency` (string | null, required): ISO 4217 code (EUR). Null when price is null.
- `requested` (string, required): The url or webcode passed in.
- `attributes` (array, required): The rows of the technical data section.
- `breadcrumb` (array, required): The category path of the page.
- `ean` (string | null, optional): The European article number (GTIN).
- `brand` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated the product.
- `cashback` (number | null, optional): The cashback a promotion of the manufacturer gives, when one applies.
- `delivery` (string | null, optional): The delivery line of the price box, with its dates and cost, for example Lieferung 19.12.2026 - 21.12.2026 für 6.99 €. Null when the page shows none.
- `headline` (string | null, optional): The full title of the page, with the brand and the main features.
- `condition` (string | null, optional): The display-item label the page shows (Aussteller); null for a new product.
- `documents` (array, optional): The files the page offers (manuals, safety notes, data sheets).
- `image_url` (string | null, optional): The main picture, full size.
- `article_id` (string | null, optional): The article id of the site (e_<n>), as search-products returns it.
- `buy_action` (string | null, optional): What the buy button of the page does, as the site codes it, for example ORDER, or NONE when the product is sold on request.
- `description` (string | null, optional): The text of the description section.
- `availability` (string | null, optional): The online availability code of the site, for example AVAILABLE.
- `manufacturer` (string | null, optional)
- `online_stock` (integer | null, optional): The number of items the online shop has.
- `product_type` (string | null, optional)
- `review_count` (integer | null, optional): The number of ratings the average is made of.
- `cashback_title` (string | null, optional)
- `shipping_price` (number | null, optional): What parcel delivery adds to the price, in currency; 0 when it is free.
- `direct_discount` (number | null, optional): The amount a promotion takes off the price, when one applies.
- `feature_bullets` (array, optional): The key features listed next to the picture.
- `rating_breakdown` (object | null, optional): The number of ratings for each star value, for example {"5_star": 370}.
- `delivery_days_max` (integer | null, optional): The longest delivery time, in working days.
- `delivery_days_min` (integer | null, optional): The shortest delivery time, in working days.
- `text_review_count` (integer | null, optional): The number of reviews with a text, which the reviews section pages through.
- `price_after_cashback` (number | null, optional)
- `condition_description` (string | null, optional): The text the page gives under the display-item label.
- `direct_discount_title` (string | null, optional)
- `price_before_discount` (number | null, optional): The struck-through price the page shows next to the price. Null when it shows none.
- `manufacturer_part_number` (string | null, optional)
- `price_before_discount_kind` (string | null, optional): What the price before the discount is, as the site codes it: uvp is the manufacturer's recommended price.

## FAQ

### What does "Get expert.de product" do?

Reads one product of expert.de, the German electronics shop, from its URL or its webcode. Returns its name, brand, EAN, category path, online price in EUR, the price before a discount (the manufacturer's recommended price) and any promotion or cashback, availability, online stock, the delivery line with its dates and cost, shipping price, condition (Aussteller for a display item), badges, pictures, key features, description, technical data, variants with their price, documents, the rating with its count and breakdown, and the reviews the reviews section shows first. A product with no rating returns rating null and reviews empty; a product sold on request only returns price null.

### How do I automatically get expert.de product on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product

### Is there a expert.de API to get expert.de product?

You do not need one. "Get expert.de product" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Optional: url, webcode.

### What does it return?

It returns ean, url, name, brand, price, badges, images, rating, options, reviews, webcode, cashback, currency, delivery, headline, condition, documents, image_url, requested, article_id, attributes, breadcrumb, buy_action, description, availability, manufacturer, online_stock, product_type, review_count, cashback_title, shipping_price, direct_discount, feature_bullets, rating_breakdown, delivery_days_max, delivery_days_min, text_review_count, price_after_cashback, condition_description, direct_discount_title, price_before_discount, manufacturer_part_number, price_before_discount_kind.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It only reads. It looks things up on expert.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/get-product
