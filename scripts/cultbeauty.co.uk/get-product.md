# Get Cult Beauty UK product

Automatically get Cult Beauty UK product on cultbeauty.co.uk. Read one product of cultbeauty.co.uk from its URL or its id: name, brand, price and the recommended retail price it is reduced from, in GBP, gallery pictures, stock line, rating and review count, offer badge, sizes or shades with the selected one, description, and the reviews the page shows. A product that is gone, or a link that leads to another product, is refused with what the page showed.

- Site: cultbeauty.co.uk
- Address: `reduck/cultbeauty.co.uk/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultbeauty.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products returns it. Used when url is absent.
- `url` (string, optional): The product's address on cultbeauty.co.uk, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `images` (array, required)
- `reviews` (array, required)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): A code the page gives to pay less than price, in its words, with its condition (such as a code for new customers). Null when the page shows none.
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): Null: the product page shows no delivery line of its own.
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `reviews_shown` (string | null, optional)
- `variant_label` (string | null, optional)
- `shipping_price` (number | null, optional): Null: the product page shows no delivery price of its own.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Cult Beauty UK product" do?

Read one product of cultbeauty.co.uk from its URL or its id: name, brand, price and the recommended retail price it is reduced from, in GBP, gallery pictures, stock line, rating and review count, offer badge, sizes or shades with the selected one, description, and the reviews the page shows. A product that is gone, or a link that leads to another product, is refused with what the page showed.

### How do I automatically get Cult Beauty UK product on cultbeauty.co.uk?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/get-product

### Is there a cultbeauty.co.uk API to get Cult Beauty UK product?

You do not need one. "Get Cult Beauty UK product" drives the real cultbeauty.co.uk pages in a browser, so it works whether or not cultbeauty.co.uk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, badge, brand, price, coupon, images, rating, reviews, currency, delivery, ships_to, variants, condition, list_price, price_text, description, availability, review_count, reviews_shown, variant_label, shipping_price, list_price_text.

### Do I need to be logged in to cultbeauty.co.uk?

No. It only uses pages of cultbeauty.co.uk that are reachable without signing in.

### Does it change anything on cultbeauty.co.uk, or only read data?

It only reads. It looks things up on cultbeauty.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultbeauty.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultbeauty.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultbeauty.co.uk/get-product
