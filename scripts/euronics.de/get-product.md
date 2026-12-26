# Get Euronics Germany product

Automatically get Euronics Germany product on euronics.de. Read one EURONICS Germany (euronics.de) product page by its link or its article number (the id of Search Euronics Germany products), for a German postcode when one is given: price, seller and shipping cost change with the place, which ships_to names. Returns the name, brand, article number, barcode number, category path, price and the struck-through price with its label (UVP) and saving in euros, the shipping cost line, the delivery line and the seller of the delivery offer (a Euronics dealer), the pickup line, rating and review count, every picture, the description and the return days. A product sold only in stores has a pickup line and no delivery line. A link, id or postcode the shop does not know fails with an error that says so. Texts are in German.

- Site: euronics.de
- Address: `reduck/euronics.de/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.de/get-product
```

## Input

- `product` (string, required): The product link on euronics.de, or its article number (id from Search Euronics Germany products).
- `zipCode` (string, optional): German postcode the price, seller and delivery are for, for example 80331. Without it, the site picks a place from the visitor's address: ships_to says which.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page names, as postcode and town. Null when it names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `pickup` (string | null, optional)
- `seller` (string | null, optional)
- `discount` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `return_days` (integer | null, optional)
- `shipping_text` (string | null, optional)
- `delivery_title` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Euronics Germany product" do?

Read one EURONICS Germany (euronics.de) product page by its link or its article number (the id of Search Euronics Germany products), for a German postcode when one is given: price, seller and shipping cost change with the place, which ships_to names. Returns the name, brand, article number, barcode number, category path, price and the struck-through price with its label (UVP) and saving in euros, the shipping cost line, the delivery line and the seller of the delivery offer (a Euronics dealer), the pickup line, rating and review count, every picture, the description and the return days. A product sold only in stores has a pickup line and no delivery line. A link, id or postcode the shop does not know fails with an error that says so. Texts are in German.

### How do I automatically get Euronics Germany product on euronics.de?

Ask an AI agent connected to Reduck to run reduck/euronics.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/get-product

### Is there a euronics.de API to get Euronics Germany product?

You do not need one. "Get Euronics Germany product" drives the real euronics.de pages in a browser, so it works whether or not euronics.de offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, images, pickup, rating, seller, currency, delivery, discount, ships_to, condition, breadcrumb, list_price, price_text, description, return_days, availability, review_count, shipping_text, delivery_title, shipping_price, list_price_label.

### Do I need to be logged in to euronics.de?

No. It only uses pages of euronics.de that are reachable without signing in.

### Does it change anything on euronics.de, or only read data?

It only reads. It looks things up on euronics.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.de/get-product
