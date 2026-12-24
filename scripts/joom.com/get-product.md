# Get Joom product

Automatically get Joom product on joom.com. Get one joom.com product from its URL or its id: name, the price the page shows first (the lowest of its variants, written "ab" when variants differ), the highest variant price, currency, pictures, rating and rating count, seller, the number sold as Joom writes it, stock, the delivery line ("Ca. 6–11 Werktage · 5 € pro Bestellung"), shipping price, description and each variant with its colour or size, price, stock and delivery options. A link to a product that no longer exists fails with an error.

- Site: joom.com
- Address: `reduck/joom.com/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joom.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joom.com/get-product
```

## Input

- `id` (string, optional): The product id, as Search Joom products returns it.
- `url` (string, optional): The product's joom.com URL, e.g. https://www.joom.com/de/products/5f6ca9ea74b0790107e2f5c7. Give url or id.
- `language` (string, optional): Joom store language when id is given, e.g. de, fr, en.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first: the lowest variant price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page names for its delivery line, in its words, e.g. Lieferung nach Deutschland. Joom takes the country of the connection.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `badges` (array, optional): The lines under the name as the page writes them, e.g. Mehr als 1000 verkauft.
- `seller` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `max_price` (number | null, optional)
- `list_price` (number | null, optional)
- `price_from` (boolean, optional): True when variants differ in price and the page writes ab before it.
- `description` (string | null, optional)

## FAQ

### What does "Get Joom product" do?

Get one joom.com product from its URL or its id: name, the price the page shows first (the lowest of its variants, written "ab" when variants differ), the highest variant price, currency, pictures, rating and rating count, seller, the number sold as Joom writes it, stock, the delivery line ("Ca. 6–11 Werktage · 5 € pro Bestellung"), shipping price, description and each variant with its colour or size, price, stock and delivery options. A link to a product that no longer exists fails with an error.

### How do I automatically get Joom product on joom.com?

Ask an AI agent connected to Reduck to run reduck/joom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/get-product

### Is there a joom.com API to get Joom product?

You do not need one. "Get Joom product" drives the real joom.com pages in a browser, so it works whether or not joom.com offers an API for this.

### What information do I need to provide?

Optional: id, url, language.

### What does it return?

It returns id, url, name, price, badges, images, rating, seller, currency, delivery, in_stock, ships_to, variants, condition, max_price, list_price, price_from, description, availability, review_count, shipping_price.

### Do I need to be logged in to joom.com?

No. It only uses pages of joom.com that are reachable without signing in.

### Does it change anything on joom.com, or only read data?

It only reads. It looks things up on joom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joom.com/get-product
