# Get Kaufland product

Automatically get Kaufland product on kaufland.de. Get one kaufland.de product from its link: price in euros, seller, shipping, stock, rating and variants.

- Site: kaufland.de
- Address: `reduck/kaufland.de/get-product`
- Updated: 2026-12-12 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a product's details and its best offer. You also get the brand, barcode, category, description and return days. It takes the link that the Search Kaufland products script gives. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kaufland.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kaufland.de/get-product
```

## Input

- `url` (string, required): The product's link as Search Kaufland products or List Kaufland deals returns it (https://www.kaufland.de/product/<id>/). With ?id_unit=<offer id>, it reads that offer.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `variants` (array, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay, as the page shows it. When the page has a voucher active, it is the price with the voucher: see voucher.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `voucher` (string | null, optional): What the page says when price includes a voucher it activates itself, for example Preis ohne Gutschein: 109,99 €. Null when there is none.
- `category` (string | null, optional)
- `currency` (string | null, optional): The currency of price, as a code: EUR. Null when price is null.
- `delivery` (string | null, optional): The delivery cost and the delivery window, in German, for example zzgl. 4,99 € Versand, Mi. 16. – Mo. 21. Dezember. Null when none is shown.
- `condition` (string | null, optional): The condition shown, in German, for example Gebraucht – Wie neu. Null when none is shown, as for a new product.
- `list_price` (number | null, optional): The struck-through price, or the recommended retail price (UVP). Null when none is shown.
- `description` (string | null, optional)
- `return_days` (integer | null, optional)
- `stock_state` (string | null, optional): The stock state in the page's data, for example InStock.
- `availability` (string | null, optional): The stock line, in German (Nur noch 1 zu diesem Preis), else the delivery window (Di. 15. – Mi. 16. Dezember). Null when the page shows neither.
- `review_count` (integer | null, optional)
- `shipping_fee` (number | null, optional): The same value as shipping_price.
- `shipping_price` (number | null, optional): The delivery cost of this seller's offer, in euros. 0 when delivery is free. Null when none is shown.

## FAQ

### What does "Get Kaufland product" do?

Read one kaufland.de product by its link: name, brand, barcode (gtin), category, description, image, the buy-box price in euros with its seller, shipping fee, return days and stock state, rating, review count, and the product's variants with their ids and attributes. Takes the link Search Kaufland products returns.

### How do I automatically get Kaufland product on kaufland.de?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/get-product

### Is there a kaufland.de API to get Kaufland product?

You do not need one. "Get Kaufland product" drives the real kaufland.de pages in a browser, so it works whether or not kaufland.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, price, images, rating, seller, voucher, category, currency, delivery, variants, condition, list_price, description, return_days, stock_state, availability, review_count, shipping_fee, shipping_price.

### Do I need to be logged in to kaufland.de?

No. It only uses pages of kaufland.de that are reachable without signing in.

### Does it change anything on kaufland.de, or only read data?

It only reads. It looks things up on kaufland.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kaufland.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kaufland.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kaufland.de/get-product
