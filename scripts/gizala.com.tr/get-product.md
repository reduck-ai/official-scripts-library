# Get gizala.com.tr product

Automatically get gizala.com.tr product on gizala.com.tr. Read one product of gizala.com.tr, a Turkish shop of consoles, games and figures, from its URL or its id (as Search gizala.com.tr products returns them): name, brand, price and price before a discount in Turkish lira, discount badge, pictures, its free delivery badge, category path, description, average rating and the reviews the page shows, with their author as the page masks it, date, stars and text. A product that does not exist or is no longer sold fails with cause "not_found".

- Site: gizala.com.tr
- Address: `reduck/gizala.com.tr/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gizala.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/get-product
```

## Input

- `id` (string, optional): The product's id, for example 5612 (the number after urun in its URL). Give url or id.
- `url` (string, optional): The product's page, for example https://www.gizala.com.tr/zelda-tears-of-the-kingdom-limited-collectors-edition-urun5612.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5 of the reviews tab. Null when no one rated it.
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery badge of the page ("Ücretsiz Kargo"). Null when it shows none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page shows no stock line: its delivery badge ("Ücretsiz Kargo"), else null.
- `review_count` (integer | null, required): Null: the page shows no review count beside the rating; reviews lists the reviews it shows.
- `shipping_price` (number | null, required): 0 when the page shows its free delivery badge, else null.
- `brand` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)

## FAQ

### What does "Get gizala.com.tr product" do?

Read one product of gizala.com.tr, a Turkish shop of consoles, games and figures, from its URL or its id (as Search gizala.com.tr products returns them): name, brand, price and price before a discount in Turkish lira, discount badge, pictures, its free delivery badge, category path, description, average rating and the reviews the page shows, with their author as the page masks it, date, stars and text. A product that does not exist or is no longer sold fails with cause "not_found".

### How do I automatically get gizala.com.tr product on gizala.com.tr?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/get-product

### Is there a gizala.com.tr API to get gizala.com.tr product?

You do not need one. "Get gizala.com.tr product" drives the real gizala.com.tr pages in a browser, so it works whether or not gizala.com.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, rating, reviews, currency, delivery, condition, categories, list_price, price_text, description, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to gizala.com.tr?

No. It only uses pages of gizala.com.tr that are reachable without signing in.

### Does it change anything on gizala.com.tr, or only read data?

It only reads. It looks things up on gizala.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gizala.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gizala.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gizala.com.tr/get-product
