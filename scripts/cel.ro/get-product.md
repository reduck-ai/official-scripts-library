# Get cel.ro product

Automatically get cel.ro product on cel.ro. Read one product of cel.ro, the Romanian marketplace, from its page URL (as Search cel.ro products returns it): id, name, product code, brand, categories, price in lei (RON), stock line as the page writes it ("In stoc furnizor", "Stoc limitat"), warranty, seller, pictures, the courier delivery line when the page shows it, description, specifications and the product's reviews shown on its page. A link that no longer leads to a product page fails with an error. cel.ro names no delivery place and rates no product with stars on its page: ships_to, rating and review_count are null then.

- Site: cel.ro
- Address: `reduck/cel.ro/get-product`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cel.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cel.ro/get-product
```

## Input

- `url` (string, required): The product's page on cel.ro, e.g. https://www.cel.ro/apple-iphone-16-128gb-indian-spec-black-pMCMxNDAqMyQ-l/

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: cel.ro shows no star rating for a product (the stars beside the seller are the shop's Google rating).
- `currency` (string | null, required)
- `delivery` (string | null, required): The courier delivery line, in the page's words ("Livrare prin curier: Livrare GRATUITA").
- `ships_to` (string | null, required): Null: cel.ro names no delivery place; it delivers in Romania.
- `condition` (string | null, required): Null: the page states no condition (a refurbished item says so in its name).
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the courier line says delivery is free, null when the page shows no price for it.
- `id` (string | null, optional)
- `code` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `warranty` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The price before a discount, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get cel.ro product" do?

Read one product of cel.ro, the Romanian marketplace, from its page URL (as Search cel.ro products returns it): id, name, product code, brand, categories, price in lei (RON), stock line as the page writes it ("In stoc furnizor", "Stoc limitat"), warranty, seller, pictures, the courier delivery line when the page shows it, description, specifications and the product's reviews shown on its page. A link that no longer leads to a product page fails with an error. cel.ro names no delivery place and rates no product with stars on its page: ships_to, rating and review_count are null then.

### How do I automatically get cel.ro product on cel.ro?

Ask an AI agent connected to Reduck to run reduck/cel.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cel.ro/get-product

### Is there a cel.ro API to get cel.ro product?

You do not need one. "Get cel.ro product" drives the real cel.ro pages in a browser, so it works whether or not cel.ro offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, code, name, brand, price, images, rating, seller, reviews, currency, delivery, ships_to, warranty, condition, categories, list_price, price_text, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to cel.ro?

No. It only uses pages of cel.ro that are reachable without signing in.

### Does it change anything on cel.ro, or only read data?

It only reads. It looks things up on cel.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cel.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cel.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cel.ro/get-product
