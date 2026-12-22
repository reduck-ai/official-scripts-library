# Get Fnac Belgium product

Automatically get Fnac Belgium product on fnac.be. Read one Fnac Belgium (fnac.be, French-language store) product from its Fnac id or product page link: name, price, list price, the first delivery line and its price (shipping_price, null when the delivery is free only under a condition), availability as the page shows it (the stock line of an offer Fnac sells, else the first delivery line), the condition the page shows for a used or refurbished offer, rating, review count, brand, every picture of its gallery, description, characteristics, seller and the offers of other sellers. An id that does not exist fails with an error that says so.

- Site: fnac.be
- Address: `reduck/fnac.be/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.be/get-product
```

## Input

- `product` (string, required): Fnac Belgium product id as Search Fnac Belgium products returns it, for example a18241010 or mp40653200, or a fnac.be product page link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros of the offer shown first.
- `images` (array, required): Every picture of the page's gallery, main picture first (videos left out). Empty when the page shows none.
- `offers` (array, required): Offers listed on the page, the one shown first included.
- `rating` (number | null, required): Average stars out of 5, null when there are no reviews.
- `seller` (object | null, required)
- `currency` (string, required): EUR.
- `delivery` (string | null, required): The first delivery option the page shows for the offer shown, in French, its parts joined with " - ": the option, its price, and its date, for example Rapide - Gratuit - à partir du 19 décembre. Null when the page shows none.
- `condition` (string | null, required): The condition the page shows for a used or refurbished offer shown, in French. Null when the page shows none.
- `attributes` (array, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Struck-through reference price in euros, null when none is shown.
- `availability` (string | null, required): The stock line the page shows for an offer Fnac sells (En stock en ligne), else the first delivery line of the offer. Null when the page shows neither.
- `requested_id` (string, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What the first delivery option adds to price, in euros. 0 when the page says it is free. Null when the page shows no delivery price, or one under a condition.
- `ean` (string | null, optional)
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `category` (string | null, optional)
- `image_url` (string | null, optional)
- `description` (string | null, optional)
- `condition_code` (string | null, optional)
- `availability_text` (string | null, optional)
- `schema_availability` (string | null, optional)

## FAQ

### What does "Get Fnac Belgium product" do?

Read one Fnac Belgium (fnac.be, French-language store) product from its Fnac id or product page link: name, price, list price, the first delivery line and its price (shipping_price, null when the delivery is free only under a condition), availability as the page shows it (the stock line of an offer Fnac sells, else the first delivery line), the condition the page shows for a used or refurbished offer, rating, review count, brand, every picture of its gallery, description, characteristics, seller and the offers of other sellers. An id that does not exist fails with an error that says so.

### How do I automatically get Fnac Belgium product on fnac.be?

Ask an AI agent connected to Reduck to run reduck/fnac.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/get-product

### Is there a fnac.be API to get Fnac Belgium product?

You do not need one. "Get Fnac Belgium product" drives the real fnac.be pages in a browser, so it works whether or not fnac.be offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, ean, mpn, url, name, brand, price, images, offers, rating, seller, category, currency, delivery, condition, image_url, attributes, breadcrumb, list_price, description, availability, requested_id, review_count, condition_code, shipping_price, availability_text, schema_availability.

### Do I need to be logged in to fnac.be?

No. It only uses pages of fnac.be that are reachable without signing in.

### Does it change anything on fnac.be, or only read data?

It only reads. It looks things up on fnac.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.be/get-product
