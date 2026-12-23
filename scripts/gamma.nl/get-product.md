# Get GAMMA.nl product

Automatically get GAMMA.nl product on gamma.nl. Read one product of GAMMA Netherlands (gamma.nl) from its URL or its id (for example B377060): name, brand, EAN, description, price in euros and whether it is the GAMMA Voordeelpas price, pictures, online stock line, home delivery price and line, average rating and review count. A product that no longer exists fails with an error.

- Site: gamma.nl
- Address: `reduck/gamma.nl/get-product`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamma.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamma.nl/get-product
```

## Input

- `id` (string, optional): The product's id, the part after /p/ in its URL (for example B377060). Used when url is not given.
- `url` (string, optional): The product's page on gamma.nl, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows for everyone, in euros.
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line, as the page writes it.
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional): Null: GAMMA's delivery line names no place; it is one promise for the Netherlands.
- `condition` (string | null, optional): Null: GAMMA sells new products and states no condition.
- `description` (string | null, optional)
- `availability` (string | null, optional): The online stock line, as the page writes it (Online op voorraad), else the home delivery line.
- `member_price` (number | null, optional): The price for members of member_price_tier (GAMMA Voordeelpas), in euros. Null when the page gives none.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): The price of home delivery, in euros; 0 when the page says it is free.
- `member_price_tier` (string | null, optional)
- `price_valid_until` (string | null, optional)

## FAQ

### What does "Get GAMMA.nl product" do?

Read one product of GAMMA Netherlands (gamma.nl) from its URL or its id (for example B377060): name, brand, EAN, description, price in euros and whether it is the GAMMA Voordeelpas price, pictures, online stock line, home delivery price and line, average rating and review count. A product that no longer exists fails with an error.

### How do I automatically get GAMMA.nl product on gamma.nl?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/get-product

### Is there a gamma.nl API to get GAMMA.nl product?

You do not need one. "Get GAMMA.nl product" drives the real gamma.nl pages in a browser, so it works whether or not gamma.nl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, images, rating, currency, delivery, in_stock, ships_to, condition, description, availability, member_price, review_count, shipping_price, member_price_tier, price_valid_until.

### Do I need to be logged in to gamma.nl?

No. It only uses pages of gamma.nl that are reachable without signing in.

### Does it change anything on gamma.nl, or only read data?

It only reads. It looks things up on gamma.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamma.nl/get-product
