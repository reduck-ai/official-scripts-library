# Get INTERSPORT Switzerland product

Automatically get INTERSPORT Switzerland product on intersport.ch. Read one product of the INTERSPORT Switzerland online shop (intersport.ch) from its URL or its id (the handle that Search INTERSPORT Switzerland products returns): its name as the page writes it (brand · name), brand, gender and sport line, price and list_price (the struck-through price before a reduction) in CHF, badges (such as -30% and SALE), colour, sizes with whether each is available, other colours, pictures, the delivery line, the product's specifications (article number, manufacturer number, sport, type), its description and the shop's service lines. The shop shows no product ratings or reviews: rating and review_count are null. shipping_price is null because the page only gives free delivery from a basket of CHF 50. A product that no longer exists fails with cause "not_found".

- Site: intersport.ch
- Address: `reduck/intersport.ch/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intersport.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intersport.ch/get-product
```

## Input

- `id` (string, optional): The product's handle, as Search INTERSPORT Switzerland products returns it. Used when url is not given.
- `url` (string, optional): The product's page, e.g. https://www.intersport.ch/products/on-cloudrunner-3-running-trailrunningschuhe-427766 (also /fr/products/...).
- `language` (string, optional): Language of the page when id is given: de (default) or fr.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): brand · name, as the page's title writes it.
- `brand` (string | null, required)
- `color` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `badges` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Always null: the shop shows no product ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, e.g. "Lieferung in 1-3 Arbeitstagen".
- `condition` (string | null, required)
- `list_price` (number | null, required): The struck-through price. Null when none.
- `availability` (string | null, required): The page's stock or delivery line, e.g. "Lieferung in 1-3 Arbeitstagen".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives delivery free only from a minimum basket.
- `subtitle` (string | null, optional): The line under the name: gender · sport.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `service_lines` (array, optional): The shop's lines under the buttons, e.g. free delivery from CHF 50, returns.
- `specifications` (object, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get INTERSPORT Switzerland product" do?

Read one product of the INTERSPORT Switzerland online shop (intersport.ch) from its URL or its id (the handle that Search INTERSPORT Switzerland products returns): its name as the page writes it (brand · name), brand, gender and sport line, price and list_price (the struck-through price before a reduction) in CHF, badges (such as -30% and SALE), colour, sizes with whether each is available, other colours, pictures, the delivery line, the product's specifications (article number, manufacturer number, sport, type), its description and the shop's service lines. The shop shows no product ratings or reviews: rating and review_count are null. shipping_price is null because the page only gives free delivery from a basket of CHF 50. A product that no longer exists fails with cause "not_found".

### How do I automatically get INTERSPORT Switzerland product on intersport.ch?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/get-product

### Is there a intersport.ch API to get INTERSPORT Switzerland product?

You do not need one. "Get INTERSPORT Switzerland product" drives the real intersport.ch pages in a browser, so it works whether or not intersport.ch offers an API for this.

### What information do I need to provide?

Optional: id, url, language.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, images, rating, currency, delivery, subtitle, condition, list_price, price_text, description, availability, other_colors, review_count, service_lines, shipping_price, specifications, list_price_text.

### Do I need to be logged in to intersport.ch?

No. It only uses pages of intersport.ch that are reachable without signing in.

### Does it change anything on intersport.ch, or only read data?

It only reads. It looks things up on intersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intersport.ch/get-product
