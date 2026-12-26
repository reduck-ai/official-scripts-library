# Get Fnac Portugal product

Automatically get Fnac Portugal product on fnac.pt. Read one Fnac Portugal (fnac.pt) product from its Fnac id or product page link: name, price, member price, price before a discount, the first delivery option with its price and date, availability, condition, rating, review count and the reviews the page shows, brand, every picture of its gallery, variants (capacity, colour) with their links, characteristics, description, seller and the offers of other sellers. Prices are in euros. A product that no one sells now has a null price and the page's words in availability. Fnac's delivery line names no place, so ships_to is null. An id that does not exist fails with an error that says so. Texts are in Portuguese.

- Site: fnac.pt
- Address: `reduck/fnac.pt/get-product`
- Updated: 2026-12-24 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.pt/get-product
```

## Input

- `product` (string, required): Fnac Portugal product id as Search Fnac Portugal products returns it, for example a13297856 or mp26217324, or a www.fnac.pt product page link.

## Output

- `id` (string, required): The id of the page Fnac opened.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price in euros of the offer shown first, without the Fnac card. Null when no one sells the product now.
- `images` (array, required): Every picture of the gallery, main one first. Empty when the page shows none.
- `offers` (array, required): The offers the page lists, the one shown first included.
- `rating` (number | null, required): Average stars out of 5.
- `seller` (object | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option, its parts joined with " - ", for example Expresso - Gratuito - segunda-feira 28 dezembro.
- `ships_to` (string | null, required): Null: Fnac names no place for its delivery.
- `condition` (string | null, required): The condition the page shows for the offer, for example Novo or Segunda-mão: Muito bom estado. Null when it shows none.
- `list_price` (number | null, required): The price shown before a discount, or the manufacturer's price (PVPR). Null when none is shown.
- `availability` (string | null, required): The stock line of the page, else its first delivery line, else its store line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What the first delivery option adds to price, in euros. 0 when the page says it is free.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The labels of the price box, for example PROMOÇÃO NATAL KIDS or -30%.
- `reviews` (array, optional): The reviews the product page shows, not all of them when there are many.
- `category` (string | null, optional)
- `variants` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `member_price` (number | null, optional): Price for holders of the Fnac card, when the page shows one.
- `condition_code` (string | null, optional)
- `list_price_label` (string | null, optional): PVPR when list_price is the manufacturer's recommended price.
- `store_availability` (string | null, optional): The line about stores, with the store it names.

## FAQ

### What does "Get Fnac Portugal product" do?

Read one Fnac Portugal (fnac.pt) product from its Fnac id or product page link: name, price, member price, price before a discount, the first delivery option with its price and date, availability, condition, rating, review count and the reviews the page shows, brand, every picture of its gallery, variants (capacity, colour) with their links, characteristics, description, seller and the offers of other sellers. Prices are in euros. A product that no one sells now has a null price and the page's words in availability. Fnac's delivery line names no place, so ships_to is null. An id that does not exist fails with an error that says so. Texts are in Portuguese.

### How do I automatically get Fnac Portugal product on fnac.pt?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/get-product

### Is there a fnac.pt API to get Fnac Portugal product?

You do not need one. "Get Fnac Portugal product" drives the real fnac.pt pages in a browser, so it works whether or not fnac.pt offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, offers, rating, seller, reviews, category, currency, delivery, ships_to, variants, condition, attributes, breadcrumb, list_price, description, availability, member_price, review_count, condition_code, shipping_price, list_price_label, store_availability.

### Do I need to be logged in to fnac.pt?

No. It only uses pages of fnac.pt that are reachable without signing in.

### Does it change anything on fnac.pt, or only read data?

It only reads. It looks things up on fnac.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.pt/get-product
