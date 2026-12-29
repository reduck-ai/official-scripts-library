# Get A101 product

Automatically get A101 product on a101.com.tr. Fetch one product page of A101 (a101.com.tr), the Turkish discount supermarket, by its link or its id, from any of its storefronts: Kapıda (groceries), Ekstra (electronics, home, clothing) or Pati (pets). Returns the name, brand, price and price before the discount in Turkish lira, coupon, discount label, pictures, stock line, delivery line and whether delivery is free, badges, colour and size, the other sizes and colours with their price and stock, instalment plans by card, description, country of origin, barcode and category path. coupon is a lower price that Kapıda gives on a condition, in its words: a minimum basket ("₺149,50 10 TL Sepette") or a quantity ("₺108,00 20 tanesi"); price is the one without it. For clothing, a link ending in ?s=37 opens size 37. A101 shows no ratings or reviews. Kapıda prices and stock are those of the store the site shows a visitor with no address, as choosing an address needs an account; ships_to is null. A product that A101 no longer sells is refused.

- Site: a101.com.tr
- Address: `reduck/a101.com.tr/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/a101.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/get-product
```

## Input

- `id` (string, optional): The product id, as Search A101 products returns it, when you have no link.
- `url` (string, optional): The link of an A101 product, as Search A101 products returns it, e.g. https://www.a101.com.tr/market/..._p-30001081.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the coupon.
- `coupon` (string | null, required): A lower price and what to do to get it, in the shop's words: "₺149,50 10 TL Sepette" is 149.50 TL in a basket of 10 TL or more, "₺108,00 20 tanesi" is 108 TL for 20. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: A101 shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `storefront` (string, required)
- `availability` (string | null, required): The stock line of the page, else its delivery line. Null when the page shows neither, as for a Kapıda product in stock: in_stock then says it.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says Kargo Bedava (free delivery), else null.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `badges` (array, optional)
- `barcode` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `return_days` (integer | null, optional)
- `installments` (array, optional)
- `discount_label` (string | null, optional)
- `country_of_origin` (string | null, optional)

## FAQ

### What does "Get A101 product" do?

Fetch one product page of A101 (a101.com.tr), the Turkish discount supermarket, by its link or its id, from any of its storefronts: Kapıda (groceries), Ekstra (electronics, home, clothing) or Pati (pets). Returns the name, brand, price and price before the discount in Turkish lira, coupon, discount label, pictures, stock line, delivery line and whether delivery is free, badges, colour and size, the other sizes and colours with their price and stock, instalment plans by card, description, country of origin, barcode and category path. coupon is a lower price that Kapıda gives on a condition, in its words: a minimum basket ("₺149,50 10 TL Sepette") or a quantity ("₺108,00 20 tanesi"); price is the one without it. For clothing, a link ending in ?s=37 opens size 37. A101 shows no ratings or reviews. Kapıda prices and stock are those of the store the site shows a visitor with no address, as choosing an address needs an account; ships_to is null. A product that A101 no longer sells is refused.

### How do I automatically get A101 product on a101.com.tr?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/get-product

### Is there a a101.com.tr API to get A101 product?

You do not need one. "Get A101 product" drives the real a101.com.tr pages in a browser, so it works whether or not a101.com.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, size, brand, color, price, badges, coupon, images, rating, barcode, currency, delivery, in_stock, ships_to, variants, condition, list_price, storefront, breadcrumbs, description, return_days, availability, installments, review_count, discount_label, shipping_price, country_of_origin.

### Do I need to be logged in to a101.com.tr?

No. It only uses pages of a101.com.tr that are reachable without signing in.

### Does it change anything on a101.com.tr, or only read data?

It only reads. It looks things up on a101.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/a101.com.tr/get-product
