# Get Cotton On product

Automatically get Cotton On product on cottonon.com. Read one product of Cotton On's US store (cottonon.com/US) from its URL or its id (style and colour, as Search Cotton On products returns it): name, brand, price, price before discount and the saving shown, promotion line, pictures of the gallery, rating and review count, colour shown and the other colours, each size with whether it can be bought online, and the delivery line. Prices are in US dollars. A product that no longer exists fails with an error.

- Site: cottonon.com
- Address: `reduck/cottonon.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cottonon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product
```

## Input

- `id` (string, optional): The product's id, e.g. 2060787-19 (from Search Cotton On products). Give url or id.
- `url` (string, optional): The product's page on cottonon.com/US, e.g. https://cottonon.com/US/low-rise-wide-jean/2060787-19.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line under the add-to-bag button, as written.
- `condition` (string | null, required): Null: the page states no condition (new items only).
- `availability` (string | null, required): The delivery line when at least one size can be bought online; null when every size is sold out online.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free with no condition; null when it depends on the order (Free delivery on orders $75+).
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `saving` (string | null, optional): The saving the page shows beside the price, as written (for example -44%).
- `promotion` (string | null, optional)
- `list_price` (number | null, optional)

## FAQ

### What does "Get Cotton On product" do?

Read one product of Cotton On's US store (cottonon.com/US) from its URL or its id (style and colour, as Search Cotton On products returns it): name, brand, price, price before discount and the saving shown, promotion line, pictures of the gallery, rating and review count, colour shown and the other colours, each size with whether it can be bought online, and the delivery line. Prices are in US dollars. A product that no longer exists fails with an error.

### How do I automatically get Cotton On product on cottonon.com?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product

### Is there a cottonon.com API to get Cotton On product?

You do not need one. "Get Cotton On product" drives the real cottonon.com pages in a browser, so it works whether or not cottonon.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, colors, images, rating, saving, currency, delivery, condition, promotion, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to cottonon.com?

No. It only uses pages of cottonon.com that are reachable without signing in.

### Does it change anything on cottonon.com, or only read data?

It only reads. It looks things up on cottonon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cottonon.com/get-product
