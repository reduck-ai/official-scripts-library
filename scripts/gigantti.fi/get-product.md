# Get Gigantti product

Automatically get Gigantti product on gigantti.fi. Read one product of gigantti.fi (Finland) from its URL or its id: name, brand, price and the price before a discount in euros, the savings label, the lowest-price-in-30-days line, pictures, web shop stock line, store pickup line, rating and review count, GTIN, manufacturer code, description and category path. Delivery price and date need a postal code on this site, so shipping_price and delivery are null. Throws a not_found error for a product that does not exist.

- Site: gigantti.fi
- Address: `reduck/gigantti.fi/get-product`
- Updated: 2026-12-14 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gigantti.fi/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/get-product
```

## Input

- `id` (string, optional): The product id (the last part of its URL, e.g. 1054966). Give url or id.
- `url` (string, optional): The product's page on gigantti.fi, as Search Gigantti products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `currency` (string | null, required)
- `mpn` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5.
- `seller` (string | null, optional)
- `savings` (string | null, optional): The savings badge as the page writes it, e.g. SÄÄSTÄ 80 €.
- `delivery` (string | null, optional): Null: the page gives delivery only for a postal code.
- `condition` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-out normal price (Norm.), null when the page shows none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The web shop stock line, in Finnish, e.g. 100+ kpl heti verkkokaupan varastosta.
- `review_count` (integer | null, optional)
- `store_pickup` (string | null, optional)
- `shipping_price` (number | null, optional): Null: the page gives delivery prices only for a postal code.
- `list_price_text` (string | null, optional)
- `lowest_price_note` (string | null, optional): The line on the lowest price of the 30 days before the campaign, as the page writes it.

## FAQ

### What does "Get Gigantti product" do?

Read one product of gigantti.fi (Finland) from its URL or its id: name, brand, price and the price before a discount in euros, the savings label, the lowest-price-in-30-days line, pictures, web shop stock line, store pickup line, rating and review count, GTIN, manufacturer code, description and category path. Delivery price and date need a postal code on this site, so shipping_price and delivery are null. Throws a not_found error for a product that does not exist.

### How do I automatically get Gigantti product on gigantti.fi?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/get-product

### Is there a gigantti.fi API to get Gigantti product?

You do not need one. "Get Gigantti product" drives the real gigantti.fi pages in a browser, so it works whether or not gigantti.fi offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpn, url, gtin, name, brand, price, images, rating, seller, savings, currency, delivery, condition, categories, list_price, description, availability, review_count, store_pickup, shipping_price, list_price_text, lowest_price_note.

### Do I need to be logged in to gigantti.fi?

No. It only uses pages of gigantti.fi that are reachable without signing in.

### Does it change anything on gigantti.fi, or only read data?

It only reads. It looks things up on gigantti.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gigantti.fi/get-product
