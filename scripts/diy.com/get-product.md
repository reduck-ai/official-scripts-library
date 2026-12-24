# Get B&Q (diy.com) product

Automatically get B&Q (diy.com) product on diy.com. Read one product of B&Q's diy.com, from its URL or its id (for example 5035048723593_BQ, or the 13-digit EAN). Returns its name, brand, EAN, category, description, price and the price before a discount with the saving, the badge (for example "Offer"), the seller, pictures, rating and review count, the home delivery line with its price, the Click + Collect and in-store stock lines, the key features and the specifications. zipCode sets the postcode to deliver to: the site takes full UK postcodes only. ships_to is the postcode the page names for delivery: without zipCode, it is the one B&Q gives the browser, or null, and then the page can show a stock line and no delivery line. The store of the collection and stock lines is the one the site picks for the browser's location. A product that no longer exists fails with an error.

- Site: diy.com
- Address: `reduck/diy.com/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diy.com/get-product
```

## Input

- `id` (string, optional): The product's id, as id in Search B&Q products (for example 5035048723593_BQ), or its 13-digit EAN. Give this or url.
- `url` (string, optional): The product's page on diy.com, ending in .prd. Give this or id.
- `zipCode` (string, optional): A full UK postcode to deliver to (for example SO30 4HW). Without it, the place is the one B&Q gives the browser, or none.

## Output

- `id` (string | null, required)
- `url` (string, required)
- `gtin` (string | null, optional)
- `name` (string, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `savings` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `in_store` (string | null, optional)
- `ships_to` (string | null, optional): The postcode the page names for delivery, for example "M1 1AE": every field is as the page shows it for that place. Null when the page names none.
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `stock_line` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `click_and_collect` (string | null, optional)

## FAQ

### What does "Get B&Q (diy.com) product" do?

Read one product of B&Q's diy.com, from its URL or its id (for example 5035048723593_BQ, or the 13-digit EAN). Returns its name, brand, EAN, category, description, price and the price before a discount with the saving, the badge (for example "Offer"), the seller, pictures, rating and review count, the home delivery line with its price, the Click + Collect and in-store stock lines, the key features and the specifications. zipCode sets the postcode to deliver to: the site takes full UK postcodes only. ships_to is the postcode the page names for delivery: without zipCode, it is the one B&Q gives the browser, or null, and then the page can show a stock line and no delivery line. The store of the collection and stock lines is the one the site picks for the browser's location. A product that no longer exists fails with an error.

### How do I automatically get B&Q (diy.com) product on diy.com?

Ask an AI agent connected to Reduck to run reduck/diy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/get-product

### Is there a diy.com API to get B&Q (diy.com) product?

You do not need one. "Get B&Q (diy.com) product" drives the real diy.com pages in a browser, so it works whether or not diy.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, gtin, name, badge, brand, price, images, rating, seller, savings, category, currency, delivery, features, in_store, ships_to, condition, list_price, price_text, stock_line, description, availability, review_count, shipping_price, specifications, list_price_text, click_and_collect.

### Do I need to be logged in to diy.com?

No. It only uses pages of diy.com that are reachable without signing in.

### Does it change anything on diy.com, or only read data?

It only reads. It looks things up on diy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diy.com/get-product
