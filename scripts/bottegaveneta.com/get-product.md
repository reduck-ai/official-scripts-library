# Get a Bottega Veneta Japan product

Automatically get a Bottega Veneta Japan product on bottegaveneta.com. Reads one product of the Japanese store of Bottega Veneta (bottegaveneta.com/ja-jp) from its URL or its product id (such as 805971V2HL18803): name, price in yen tax included, stock line, colours, pictures, description and the earliest delivery date. The site shows no ratings or reviews.

- Site: bottegaveneta.com
- Address: `reduck/bottegaveneta.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bottegaveneta.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/get-product
```

## Input

- `url` (string, required): The product page on bottegaveneta.com/ja-jp, or its id as search-products returns it (805971V2HL18803).
- `zipCode` (string, optional): A Japanese postcode (100-0001) for the delivery estimate. Without it, the page's earliest delivery date for Japan.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `color` (string | null, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional)
- `rating` (number | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `tax_note` (string | null, optional)
- `condition` (string | null, optional)
- `orderable` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `delivery_cost_note` (string | null, optional)

## FAQ

### What does "Get a Bottega Veneta Japan product" do?

Reads one product of the Japanese store of Bottega Veneta (bottegaveneta.com/ja-jp) from its URL or its product id (such as 805971V2HL18803): name, price in yen tax included, stock line, colours, pictures, description and the earliest delivery date. The site shows no ratings or reviews.

### How do I automatically get a Bottega Veneta Japan product on bottegaveneta.com?

Ask an AI agent connected to Reduck to run reduck/bottegaveneta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/get-product

### Is there a bottegaveneta.com API to get a Bottega Veneta Japan product?

You do not need one. "Get a Bottega Veneta Japan product" drives the real bottegaveneta.com pages in a browser, so it works whether or not bottegaveneta.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, color, price, colors, coupon, images, rating, currency, delivery, ships_to, tax_note, condition, orderable, list_price, price_text, description, availability, review_count, shipping_price, delivery_cost_note.

### Do I need to be logged in to bottegaveneta.com?

No. It only uses pages of bottegaveneta.com that are reachable without signing in.

### Does it change anything on bottegaveneta.com, or only read data?

It only reads. It looks things up on bottegaveneta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bottegaveneta.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bottegaveneta.com/get-product
