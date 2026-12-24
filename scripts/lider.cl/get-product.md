# Get Lider product

Automatically get Lider product on lider.cl. Read one product of Lider (Walmart Chile, lider.cl) from its URL or its id: name, brand, seller, price in Chilean pesos, price before a discount and the saving as Lider writes it, unit price, badges, pictures, availability, pickup and delivery lines, rating, review count and the reviews the page shows, its category path and its variants. When the link leads to another product, the run fails and names it.

- Site: lider.cl
- Address: `reduck/lider.cl/get-product`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lider.cl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lider.cl/get-product
```

## Input

- `id` (string, optional): Lider's item id, e.g. 00780292077754 (the id of Search Lider products). Give url or id.
- `url` (string, optional): The product's page, e.g. https://www.lider.cl/ip/Leche-Entera-Natural-Caja-1-L/00780292077754 (the url of Search Lider products).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place Lider's picker names, whose store the prices, stock and delivery are for, e.g. "Santiago, Vitacura".
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `savings` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount. Null when none is shown.
- `price_text` (string | null, optional)
- `unit_price` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Lider product" do?

Read one product of Lider (Walmart Chile, lider.cl) from its URL or its id: name, brand, seller, price in Chilean pesos, price before a discount and the saving as Lider writes it, unit price, badges, pictures, availability, pickup and delivery lines, rating, review count and the reviews the page shows, its category path and its variants. When the link leads to another product, the run fails and names it.

### How do I automatically get Lider product on lider.cl?

Ask an AI agent connected to Reduck to run reduck/lider.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/get-product

### Is there a lider.cl API to get Lider product?

You do not need one. "Get Lider product" drives the real lider.cl pages in a browser, so it works whether or not lider.cl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, pickup, rating, seller, reviews, savings, currency, delivery, in_stock, ships_to, variants, condition, categories, list_price, price_text, unit_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to lider.cl?

No. It only uses pages of lider.cl that are reachable without signing in.

### Does it change anything on lider.cl, or only read data?

It only reads. It looks things up on lider.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lider.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lider.cl/get-product
