# Get Fnac product

Automatically get Fnac product on fnac.com. Get one fnac.com product: price, list price, availability, rating and seller.

- Site: fnac.com
- Address: `reduck/fnac.com/get-product`
- Updated: 2026-12-23 (v13)
- Author: Reduck AI (reduck)

## About

Use it to check a product and its price on Fnac. Give it the Fnac id or the product link. You get the title, price, list price, availability, rating, review count, brand, images and seller. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.com/get-product
```

## Input

- `product` (string, required): Fnac product id as Search Fnac products returns it, for example a23482261 or mp51563287, or a www.fnac.com product page link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros of the offer shown first.
- `images` (array, required): Every picture of the page's gallery, main picture first, as the gallery links them on static.fnac-static.com (videos left out). Empty when the page shows none.
- `offers` (array, required): Offers listed on the page, the one shown first included.
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `seller` (object | null, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `ships_to` (null, required): The place the page names for its delivery line. Always null: Fnac names none, its home delivery is one promise for metropolitan France.
- `condition` (string | null, required): The condition the page shows for the offer shown, in French, for example Reconditionné - État : Parfait. Null when the page shows none, as for a new offer.
- `attributes` (array, required): Technical characteristics, in page order. Several values of one characteristic are joined with commas.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): The stock line the page shows for the offer shown, in French (En stock en ligne, Plus que 1 en stock). For an offer Fnac does not sell itself, which has no stock line, the first delivery line of the offer (the same text as delivery). Never the words of a button. Null when the page shows neither.
- `requested_id` (string, required)
- `review_count` (integer | null, required): Null when there are no reviews.
- `ean` (string | null, optional)
- `mpn` (string | null, optional): Manufacturer reference.
- `brand` (string | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): The first delivery option the page shows for the offer shown, in its own French words, its parts joined with " - ": the option, its price, and its date when the page shows one. For example Standard - Gratuit - à partir du 10 décembre, or Livraison Recommandée - 8,29 € - Livré entre le 11/12 et le 12/12. Null when the page shows no delivery option.
- `image_url` (string | null, optional): The main picture, the first of images.
- `description` (string | null, optional)
- `condition_code` (string | null, optional): Condition of the offer shown as Fnac codes it in its data, for example new or like-new.
- `shipping_price` (number | null, optional): What the first delivery option the page shows adds to price, in euros. 0 when the page says it is free. Null when the page shows no delivery price, or a price under a condition (a minimum basket).
- `availability_text` (string | null, optional): Availability of Fnac's own offer as the page's data writes it, in French (En Stock, Article indisponible). It is about Fnac's offer even when a Marketplace offer is shown.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its structured data, for example InStock or LimitedAvailability.

## FAQ

### What does "Get Fnac product" do?

Read one fnac.com product from its Fnac id or product page link: name, price, list price, the first delivery line and its price (shipping_price, null when the delivery is free only under a condition), availability as the page shows it (the stock line of an offer Fnac sells, else the first delivery line), the condition the page shows for a used or refurbished offer, rating, review count, brand, every picture of its gallery, seller and the offers of other sellers. An id that does not exist fails with an error that says so.

### How do I automatically get Fnac product on fnac.com?

Ask an AI agent connected to Reduck to run reduck/fnac.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.com/get-product

### Is there a fnac.com API to get Fnac product?

You do not need one. "Get Fnac product" drives the real fnac.com pages in a browser, so it works whether or not fnac.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, ean, mpn, url, name, brand, price, images, offers, rating, seller, category, currency, delivery, ships_to, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, condition_code, shipping_price, availability_text, schema_availability.

### Do I need to be logged in to fnac.com?

No. It only uses pages of fnac.com that are reachable without signing in.

### Does it change anything on fnac.com, or only read data?

It only reads. It looks things up on fnac.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.com/get-product
