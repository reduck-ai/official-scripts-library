# Get Barcodes Inc product

Automatically get Barcodes Inc product on barcodesinc.com. Fetch one product page of barcodesinc.com by its link: name, part number, brand, model, price, struck price, currency, pictures, stock line, rating and reviews, highlights and specifications, description, questions and answers, and the support plans sold with it. For many brands the shop strikes a minimum advertised price and shows its own price only in the cart: price is then that cart price, list_price the struck one, and price_note gives the words of the shop. A support plan with selected true is one the shop adds to the cart with the product, for its price on top, unless the shopper removes it. The page of a model (for example a printer sold in many configurations) also gives its versions, each with its own link, price and stock line. A product sold by phone only or discontinued has no price; replacement_url gives the product that replaces it when the page names one. A link to no product fails with an error that says so. The shop has no choice of a delivery place: its flag menu only changes the currency, US or Canadian dollars.

- Site: barcodesinc.com
- Address: `reduck/barcodesinc.com/get-product`
- Updated: 2026-12-31 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barcodesinc.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/get-product
```

## Input

- `url` (string, required): The link of the product, as Search Barcodes Inc products returns it, for example https://www.barcodesinc.com/zebra/part-ds2278-sr7u2100prw.htm, or of a model, https://www.barcodesinc.com/zebra/ds2278.htm.
- `currency` (string, optional): Currency of the prices, as the shop's flag menu sets it: USD (United States flag) or CAD (Canadian flag).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay for one, without a support plan, before delivery and tax. When price_note holds See Price, the shop shows it in the cart only. On the page of a model, its first price.
- `coupon` (string | null, required): Null: the page shows no coupon of the product. promotions gives the codes and sales the shop announces.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping offer the shop announces on the page. Null when it announces none.
- `ships_to` (string | null, required): The place that the shipping offer names.
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The price the page strikes through. Null when it strikes none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 while the shop announces free shipping on all orders. Null otherwise: it gives the price of delivery at payment.
- `id` (string | null, optional)
- `faqs` (array, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `overview` (string | null, optional)
- `versions` (array, optional): On the page of a model, the parts it lists. Empty for a single part.
- `model_url` (string | null, optional)
- `attributes` (object, optional): The detailed specifications.
- `breadcrumb` (array, optional)
- `highlights` (object, optional): The product highlights beside the price.
- `price_note` (string | null, optional): What the page says in place of its price, or beside it.
- `promotions` (array, optional): The sales that the shop announces on top of the page.
- `description` (string | null, optional)
- `part_number` (string | null, optional)
- `more_versions` (boolean, optional): True when the model has more pages of parts: search its name to read them.
- `support_plans` (array, optional)
- `replacement_url` (string | null, optional)
- `minimum_quantity` (integer | null, optional)
- `specifications_pdf` (string | null, optional)

## FAQ

### What does "Get Barcodes Inc product" do?

Fetch one product page of barcodesinc.com by its link: name, part number, brand, model, price, struck price, currency, pictures, stock line, rating and reviews, highlights and specifications, description, questions and answers, and the support plans sold with it. For many brands the shop strikes a minimum advertised price and shows its own price only in the cart: price is then that cart price, list_price the struck one, and price_note gives the words of the shop. A support plan with selected true is one the shop adds to the cart with the product, for its price on top, unless the shopper removes it. The page of a model (for example a printer sold in many configurations) also gives its versions, each with its own link, price and stock line. A product sold by phone only or discontinued has no price; replacement_url gives the product that replaces it when the page names one. A link to no product fails with an error that says so. The shop has no choice of a delivery place: its flag menu only changes the currency, US or Canadian dollars.

### How do I automatically get Barcodes Inc product on barcodesinc.com?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/get-product

### Is there a barcodesinc.com API to get Barcodes Inc product?

You do not need one. "Get Barcodes Inc product" drives the real barcodesinc.com pages in a browser, so it works whether or not barcodesinc.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: currency.

### What does it return?

It returns id, url, faqs, gtin, name, brand, model, price, badges, coupon, images, rating, reviews, currency, delivery, overview, ships_to, versions, condition, model_url, attributes, breadcrumb, highlights, list_price, price_note, promotions, description, part_number, availability, review_count, more_versions, support_plans, shipping_price, replacement_url, minimum_quantity, specifications_pdf.

### Do I need to be logged in to barcodesinc.com?

No. It only uses pages of barcodesinc.com that are reachable without signing in.

### Does it change anything on barcodesinc.com, or only read data?

It only reads. It looks things up on barcodesinc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barcodesinc.com/get-product
