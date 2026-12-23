# Get FullH4rd product

Automatically get FullH4rd product on fullh4rd.com.ar. Get one product of the FullH4rd computer store (Argentina) by its URL or id: name, product code, brand, GTIN, price (the special price for debit, transfer or cash, in Argentine pesos) with its label and note, the price without national taxes, the list price for card payment with its installments, pictures, stock lines for the web store and the shop (availability is the first one), the 24-hour dispatch badge, categories, tags and description. FullH4rd shows no ratings or reviews, and gives a delivery price only for a postcode, so those fields are null. An id or link that FullH4rd does not know fails with cause "not_found".

- Site: fullh4rd.com.ar
- Address: `reduck/fullh4rd.com.ar/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fullh4rd.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/get-product
```

## Input

- `id` (string, optional): The product id, as Search FullH4rd products returns it (for example 14565). Give url or id.
- `url` (string, optional): The product's page, such as https://fullh4rd.com.ar/prod/14565/mouse-logitech-m90-usb-910-004053. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The special price, paid by debit card, bank transfer or cash in the shop.
- `images` (array, required)
- `rating` (number | null, required): Null: FullH4rd shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The first stock line, for the web store, as the page writes it (for example Stock alto en la web).
- `review_count` (integer | null, required): Null: FullH4rd shows no reviews.
- `shipping_price` (number | null, required): Null: the page gives a delivery price only for a postcode.
- `code` (string | null, optional)
- `gtin` (string | null, optional)
- `tags` (array, optional)
- `brand` (string | null, optional)
- `stock` (array, optional)
- `badge_24hs` (boolean, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The price for card payment in one installment, shown in the installments panel.
- `price_note` (string | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `installments` (array, optional)
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional)
- `price_without_taxes` (number | null, optional)
- `price_without_taxes_text` (string | null, optional)

## FAQ

### What does "Get FullH4rd product" do?

Get one product of the FullH4rd computer store (Argentina) by its URL or id: name, product code, brand, GTIN, price (the special price for debit, transfer or cash, in Argentine pesos) with its label and note, the price without national taxes, the list price for card payment with its installments, pictures, stock lines for the web store and the shop (availability is the first one), the 24-hour dispatch badge, categories, tags and description. FullH4rd shows no ratings or reviews, and gives a delivery price only for a postcode, so those fields are null. An id or link that FullH4rd does not know fails with cause "not_found".

### How do I automatically get FullH4rd product on fullh4rd.com.ar?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/get-product

### Is there a fullh4rd.com.ar API to get FullH4rd product?

You do not need one. "Get FullH4rd product" drives the real fullh4rd.com.ar pages in a browser, so it works whether or not fullh4rd.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, code, gtin, name, tags, brand, price, stock, images, rating, currency, delivery, condition, badge_24hs, categories, list_price, price_note, price_text, description, price_label, availability, installments, review_count, shipping_price, list_price_text, list_price_label, price_without_taxes, price_without_taxes_text.

### Do I need to be logged in to fullh4rd.com.ar?

No. It only uses pages of fullh4rd.com.ar that are reachable without signing in.

### Does it change anything on fullh4rd.com.ar, or only read data?

It only reads. It looks things up on fullh4rd.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fullh4rd.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fullh4rd.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fullh4rd.com.ar/get-product
