# Get Coolshop.dk product

Automatically get Coolshop.dk product on coolshop.dk. Read one product of Coolshop.dk (Denmark) from its link or its product id, as Search Coolshop.dk products returns them: name, brand, price in Danish kroner, the price before a discount with its label and notes (for example until when it holds), badges, pictures, videos, stock line, delivery line with its cost and delay, store pickup line, rating, review count, count per star, the reviews the page shows, breadcrumb, description, specifications and the other versions (platform, colour, edition) with their product ids. availability is the pickup line when only the shop's stores have the product. status_note is what the page adds to the stock line of a product that is not in stock, for example a release date. condition is what the page writes for a used product ("Brugt - Som ny") and null for a new one. The shop names no delivery place, so ships_to is null. Texts are in Danish. An unknown product fails with a not found error.

- Site: coolshop.dk
- Address: `reduck/coolshop.dk/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolshop.dk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/get-product
```

## Input

- `id` (string, optional): The product id, for example AM83RZ. Give url or id.
- `url` (string, optional): The link of the product page, for example https://www.coolshop.dk/produkt/lego-star-wars-skywalker-saga/AM83RZ/. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required)
- `badges` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves. Coolshop has no discount codes and shows no coupon, so it is null.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5.
- `videos` (array, required)
- `options` (array, required): The choices of the page, for example Platform or Farve.
- `reviews` (array, required): The reviews the page shows.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery cost and delay, for example "Fragt fra 39 kr - Forventet levering 1 hverdag".
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required)
- `price_text` (string | null, required)
- `description` (string | null, required)
- `price_notes` (array, required): The other lines under the price, for example "Prisen gælder til og med 20. januar 2027".
- `status_note` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `store_pickup` (string | null, required): The store pickup line, for example "Reservér i butik. På lager ved 1 lokation."
- `discount_label` (string | null, required)
- `shipping_price` (number | null, required)
- `specifications` (array, required)
- `list_price_label` (string | null, required)
- `rating_breakdown` (object | null, required): The share of each number of stars, for example {"5": "100%"}.

## FAQ

### What does "Get Coolshop.dk product" do?

Read one product of Coolshop.dk (Denmark) from its link or its product id, as Search Coolshop.dk products returns them: name, brand, price in Danish kroner, the price before a discount with its label and notes (for example until when it holds), badges, pictures, videos, stock line, delivery line with its cost and delay, store pickup line, rating, review count, count per star, the reviews the page shows, breadcrumb, description, specifications and the other versions (platform, colour, edition) with their product ids. availability is the pickup line when only the shop's stores have the product. status_note is what the page adds to the stock line of a product that is not in stock, for example a release date. condition is what the page writes for a used product ("Brugt - Som ny") and null for a new one. The shop names no delivery place, so ships_to is null. Texts are in Danish. An unknown product fails with a not found error.

### How do I automatically get Coolshop.dk product on coolshop.dk?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/get-product

### Is there a coolshop.dk API to get Coolshop.dk product?

You do not need one. "Get Coolshop.dk product" drives the real coolshop.dk pages in a browser, so it works whether or not coolshop.dk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, videos, options, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, description, price_notes, status_note, availability, review_count, store_pickup, discount_label, shipping_price, specifications, list_price_label, rating_breakdown.

### Do I need to be logged in to coolshop.dk?

No. It only uses pages of coolshop.dk that are reachable without signing in.

### Does it change anything on coolshop.dk, or only read data?

It only reads. It looks things up on coolshop.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolshop.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolshop.dk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolshop.dk/get-product
