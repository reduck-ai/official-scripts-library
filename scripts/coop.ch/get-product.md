# Get a coop.ch product

Automatically get a coop.ch product on coop.ch. Read one product of the online supermarket of Coop Switzerland (coop.ch) from its link or its article number: name, brand, pack size, price and unit price in Swiss francs (CHF), the price before a reduction, the promotion as the page writes it, notices, every picture, the stock line (such as "Dieses Produkt ist zurzeit online nicht verfügbar.", null when the page shows none, as it does for a product in stock), description, product information (origin, ingredients, storage, wine profile...), breadcrumbs, average rating, review count, how many of each star, and the 5 newest reviews the page shows. With zipCode, a Swiss postcode, it also asks the page's store search for the 10 nearest Coop stores and whether each has the product; ships_to then names that place, and availability gives the store line when the product cannot be ordered online or the page has no stock line. The product page shows no delivery line, delivery price or condition: those fields are null. A link that leads to another product is refused and names it; a product that no longer exists fails with cause "not_found".

- Site: coop.ch
- Address: `reduck/coop.ch/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.ch/get-product
```

## Input

- `id` (string, optional): The article number (Artikelnummer), when no url is given.
- `url` (string, optional): The product's link on coop.ch, as search-products returns it.
- `zipCode` (string, optional): A Swiss postcode, for example 8001: the stores near it are checked for the product.
- `language` (string, optional): The language of the shop's texts. Omit to keep the one of the link, else German.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the product page shows no delivery line.
- `ships_to` (string | null, required): The place of zipCode as the page names it, for example Zürich 8001 ZH Schweiz. Null without zipCode: the page then names none.
- `condition` (string | null, required): Null: coop.ch states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words: 50% ab 2 (50% off from 2 pieces), 6.- pro 2 (2 pieces for 6 francs), 1+1. A percentage alone (20%) is taken off in the cart. price never includes it. Null when price already holds the promotion, or when there is none.
- `stores` (array | null, optional): Null without zipCode.
- `notices` (array, optional)
- `reviews` (array | null, optional)
- `quantity` (string | null, optional)
- `subtitle` (string | null, optional): The brand, or the origin for wine and meat, as the page writes it.
- `nutrition` (array, optional)
- `promotion` (string | null, optional): The promotion tag, for example 33% or 30% ab 2 (30% off from 2 pieces: price is then that of one piece).
- `list_price` (number | null, optional)
- `unit_price` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `information` (array, optional)
- `nutrition_per` (string | null, optional)
- `rating_breakdown` (array | null, optional)

## FAQ

### What does "Get a coop.ch product" do?

Read one product of the online supermarket of Coop Switzerland (coop.ch) from its link or its article number: name, brand, pack size, price and unit price in Swiss francs (CHF), the price before a reduction, the promotion as the page writes it, notices, every picture, the stock line (such as "Dieses Produkt ist zurzeit online nicht verfügbar.", null when the page shows none, as it does for a product in stock), description, product information (origin, ingredients, storage, wine profile...), breadcrumbs, average rating, review count, how many of each star, and the 5 newest reviews the page shows. With zipCode, a Swiss postcode, it also asks the page's store search for the 10 nearest Coop stores and whether each has the product; ships_to then names that place, and availability gives the store line when the product cannot be ordered online or the page has no stock line. The product page shows no delivery line, delivery price or condition: those fields are null. A link that leads to another product is refused and names it; a product that no longer exists fails with cause "not_found".

### How do I automatically get a coop.ch product on coop.ch?

Ask an AI agent connected to Reduck to run reduck/coop.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/get-product

### Is there a coop.ch API to get a coop.ch product?

You do not need one. "Get a coop.ch product" drives the real coop.ch pages in a browser, so it works whether or not coop.ch offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode, language.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, rating, stores, notices, reviews, currency, delivery, quantity, ships_to, subtitle, condition, nutrition, promotion, list_price, unit_price, breadcrumbs, description, information, availability, review_count, nutrition_per, shipping_price, rating_breakdown.

### Do I need to be logged in to coop.ch?

No. It only uses pages of coop.ch that are reachable without signing in.

### Does it change anything on coop.ch, or only read data?

It only reads. It looks things up on coop.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.ch/get-product
