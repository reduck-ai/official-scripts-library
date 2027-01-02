# Get Currys Ireland product

Automatically get Currys Ireland product on currys.ie. Fetch one Currys Ireland (currys.ie) product page by product number or product link. Returns name, link, brand, barcode number, price and price before the reduction in euros, the coupons or voucher codes that lower the price, every deal and offer of the page with its terms, rating and review count, the stock or delivery line in the page's words, store collection line, condition for a refurbished item, all images, description, key features, category path, delivery cost declared for the product, technical specifications, and every version of the product (color, size) with its own number and price. Give an Eircode to get the delivery, its cost when the page shows one, and the nearest store for that place. An unknown product number or Eircode fails with an error that says so.

- Site: currys.ie
- Address: `reduck/currys.ie/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/currys.ie/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/currys.ie/get-product
```

## Input

- `product` (string, required): Currys Ireland product number (the product_id of a search result, the number at the end of a product link), or the product link itself.
- `zipCode` (string, optional): A full Eircode of Ireland, for example D02 AF30: delivery and store collection are then those of that place. Without it, the page gives its lines for the whole country.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros (EUR), VAT included, without the coupon.
- `coupon` (string | null, required): What to do to pay less than price for this product and what it saves, in the page's words, for example Spend €500 or more on 2 or more large kitchen appliances and get 10% off. Use code MULTI10IE. With several, all of them, separated by |. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, required): The home delivery line, with its cost when the page gives one for the Eircode, for example Fast delivery for €6.99. Null when the page shows none.
- `ships_to` (string | null, required): The Eircode the page names for its delivery. Null when it names none.
- `condition` (string | null, required): The condition the page shows, for example Refurbished. Null when it shows none.
- `requested` (string, required)
- `product_id` (string, required)
- `availability` (string | null, required): The page's stock line when it shows one, else its delivery line, else its store collection line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What that delivery line adds, in euros. Null when the line gives no cost, as without an Eircode.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `offers` (array, optional): Every offer or note of the page's Deals & offers panel, with its terms. Some cut the price of another product bought with this one. Empty when there is none.
- `features` (array, optional)
- `shipping` (array, optional): The delivery cost the page's data declares for the product in Ireland.
- `variants` (array, optional): Every version of the product (color, size), this one included. Empty when there is one version.
- `was_label` (string | null, optional): The page's line on the earlier price and its dates, for example Was €249.00 (from 15/09/25 to 21/11/26).
- `breadcrumb` (array, optional)
- `collection` (string | null, optional): The store collection line; with an Eircode, the nearest store and when to collect there.
- `list_price` (number | null, optional): Price in euros before the current reduction, null when there is none.
- `stock_code` (string | null, optional): Stock as the page's data codes it, for example InStock or OutOfStock.
- `description` (string | null, optional)
- `stock_status` (string | null, optional): Stock status as Currys codes it, for example IN_STOCK.
- `discount_label` (string | null, optional): The saving as the page writes it.
- `specifications` (array, optional)
- `delivery_available` (boolean | null, optional)
- `collection_available` (boolean | null, optional)

## FAQ

### What does "Get Currys Ireland product" do?

Fetch one Currys Ireland (currys.ie) product page by product number or product link. Returns name, link, brand, barcode number, price and price before the reduction in euros, the coupons or voucher codes that lower the price, every deal and offer of the page with its terms, rating and review count, the stock or delivery line in the page's words, store collection line, condition for a refurbished item, all images, description, key features, category path, delivery cost declared for the product, technical specifications, and every version of the product (color, size) with its own number and price. Give an Eircode to get the delivery, its cost when the page shows one, and the nearest store for that place. An unknown product number or Eircode fails with an error that says so.

### How do I automatically get Currys Ireland product on currys.ie?

Ask an AI agent connected to Reduck to run reduck/currys.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/get-product

### Is there a currys.ie API to get Currys Ireland product?

You do not need one. "Get Currys Ireland product" drives the real currys.ie pages in a browser, so it works whether or not currys.ie offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns ean, url, name, brand, price, coupon, images, offers, rating, currency, delivery, features, shipping, ships_to, variants, condition, requested, was_label, breadcrumb, collection, list_price, product_id, stock_code, description, availability, review_count, stock_status, discount_label, shipping_price, specifications, delivery_available, collection_available.

### Do I need to be logged in to currys.ie?

No. It only uses pages of currys.ie that are reachable without signing in.

### Does it change anything on currys.ie, or only read data?

It only reads. It looks things up on currys.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/currys.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/currys.ie/get-product
