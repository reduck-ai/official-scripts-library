# Get FLO product

Automatically get FLO product on flo.com.tr. Fetch one product of FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, by its link or its product code: name, brand, price in Turkish lira, price before the discount, discount and campaign labels, pictures, stock line, sizes with their stock, colours with their links, rating, review count, the reviews its page shows, delivery line, badges, attributes, features, coupons, instalments, breadcrumb and seller with its services. price is the price to pay as the page shows it: price_label is "Sepette" when it applies in the cart. shipping_price is 0 when the page says shipping is free, else null, as the page then gives only the basket from which shipping is free (in the seller's services). The shop names no delivery place, so ships_to is null. A product the shop no longer has is refused with an error that says so.

- Site: flo.com.tr
- Address: `reduck/flo.com.tr/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flo.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/get-product
```

## Input

- `sku` (string, optional): The product code (Ürün Kodu), for example 101877096. Give this or url.
- `url` (string, optional): The link of the product page, as Search FLO products returns it. Give this or sku.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay, as the page shows it.
- `sizes` (array, required)
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `reviews` (array, required): The reviews the product page shows.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line: the estimated dates of the hand-over to the carrier.
- `ships_to` (string | null, required): Null: the shop names no delivery place.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price before the discount. Null when the page shows none.
- `availability` (string | null, required): The stock line of the page, for all sizes together, else its delivery line. sizes gives the stock of each size.
- `review_count` (integer | null, required): The number of ratings.
- `shipping_price` (number | null, required): 0 when the page says shipping is free (Kargo Bedava). Null otherwise.
- `color` (string | null, optional): The selected colour, when the page has a colour picker. attributes gives it otherwise.
- `badges` (array, optional)
- `colors` (array, optional): The colours of the picker, each a product of its own.
- `seller` (object | null, optional)
- `coupons` (array, optional)
- `features` (array, optional)
- `campaigns` (array, optional)
- `promotion` (string | null, optional): The campaign line above the price.
- `attributes` (object, optional): The table of product details, in the page's words.
- `breadcrumb` (array, optional)
- `price_label` (string | null, optional): The word beside the price: "Sepette" when the price applies in the cart.
- `installments` (string | null, optional)
- `discount_label` (string | null, optional)
- `favorites_count` (integer | null, optional)

## FAQ

### What does "Get FLO product" do?

Fetch one product of FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, by its link or its product code: name, brand, price in Turkish lira, price before the discount, discount and campaign labels, pictures, stock line, sizes with their stock, colours with their links, rating, review count, the reviews its page shows, delivery line, badges, attributes, features, coupons, instalments, breadcrumb and seller with its services. price is the price to pay as the page shows it: price_label is "Sepette" when it applies in the cart. shipping_price is 0 when the page says shipping is free, else null, as the page then gives only the basket from which shipping is free (in the seller's services). The shop names no delivery place, so ships_to is null. A product the shop no longer has is refused with an error that says so.

### How do I automatically get FLO product on flo.com.tr?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/get-product

### Is there a flo.com.tr API to get FLO product?

You do not need one. "Get FLO product" drives the real flo.com.tr pages in a browser, so it works whether or not flo.com.tr offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, color, price, sizes, badges, colors, images, rating, seller, coupons, reviews, currency, delivery, features, ships_to, campaigns, condition, promotion, attributes, breadcrumb, list_price, price_label, availability, installments, review_count, discount_label, shipping_price, favorites_count.

### Do I need to be logged in to flo.com.tr?

No. It only uses pages of flo.com.tr that are reachable without signing in.

### Does it change anything on flo.com.tr, or only read data?

It only reads. It looks things up on flo.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flo.com.tr/get-product
