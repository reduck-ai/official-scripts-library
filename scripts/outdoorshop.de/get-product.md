# Get an outdoorshop.de product

Automatically get an outdoorshop.de product on outdoorshop.de. Get one product of the Adventure Company outdoor shop (www.outdoorshop.de, Germany, EUR) from its URL or its id (from outdoorshop.de/search-products): name, brand, model and article number, EAN, price, the manufacturer's recommended price (UVP) and saving of a reduced product, the lowest price of the last 30 days when the page shows it, stock, New and Sale badges, its colours (each a product of its own), its sizes with article number, EAN, price and stock, pictures, categories, description, specification table and delivery options. The shop shows no reviews. A URL or an id that is not a product of the shop is refused with a message.

- Site: outdoorshop.de
- Address: `reduck/outdoorshop.de/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/outdoorshop.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/get-product
```

## Input

- `url` (string, optional): Page of a product of www.outdoorshop.de, for example https://www.outdoorshop.de/reisezubehoer/radtaschen/bike-bag-0-3.html (the url of outdoorshop.de/search-products or outdoorshop.de/list_deals). Give url or product_id.
- `product_id` (string, optional): The shop's id of the product (product_id of outdoorshop.de/search-products), for example 155508. Give url or product_id.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number, required): In EUR, VAT included, of the size the page selects.
- `currency` (string, required)
- `product_id` (string, required): The shop's id of the product in this colour.
- `ean` (string | null, optional): Of the size the page selects.
- `sku` (string | null, optional): The manufacturer's number of the product in this colour, for example 4-A002083-BP6.
- `brand` (string | null, optional)
- `color` (string | null, optional): The colour of this product, as the shop names it.
- `colors` (array, optional): The colours of the model. Each one is a product of its own, with its own page and id.
- `images` (array, optional)
- `is_new` (boolean, optional): The page shows the New badge.
- `on_sale` (boolean, optional): The page shows the Sale badge.
- `savings` (number | null, optional): What the page says the buyer saves (Sie sparen), in EUR, or null.
- `delivery` (array, optional): The delivery options the page gives, in the shop's words (for example Lieferung: Standardlieferung in 1-3 Werktagen).
- `in_stock` (boolean, optional)
- `variants` (array, optional): The sizes of the product, each with its own article number, price and stock. Empty when the product has no size.
- `image_url` (string | null, optional)
- `attributes` (array, optional): The rows of the table of the Spezifikation tab, in the shop's words. Empty when the shop gives none.
- `categories` (array, optional): The breadcrumb of the page, from the top.
- `list_price` (number | null, optional): The manufacturer's recommended price (UVP) the page strikes out, or null when the product is not reduced.
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional): The most the quantity field of the page allows for the selected size.
- `selected_sku` (string | null, optional): The Artikelnummer of the size the page selects (the first in stock), or of the product when it has no size.
- `lowest_price_30d` (number | null, optional): When the page shows it, else null.

## FAQ

### What does "Get an outdoorshop.de product" do?

Get one product of the Adventure Company outdoor shop (www.outdoorshop.de, Germany, EUR) from its URL or its id (from outdoorshop.de/search-products): name, brand, model and article number, EAN, price, the manufacturer's recommended price (UVP) and saving of a reduced product, the lowest price of the last 30 days when the page shows it, stock, New and Sale badges, its colours (each a product of its own), its sizes with article number, EAN, price and stock, pictures, categories, description, specification table and delivery options. The shop shows no reviews. A URL or an id that is not a product of the shop is refused with a message.

### How do I automatically get an outdoorshop.de product on outdoorshop.de?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/get-product

### Is there a outdoorshop.de API to get an outdoorshop.de product?

You do not need one. "Get an outdoorshop.de product" drives the real outdoorshop.de pages in a browser, so it works whether or not outdoorshop.de offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns ean, sku, url, name, brand, color, price, colors, images, is_new, on_sale, savings, currency, delivery, in_stock, variants, image_url, attributes, categories, list_price, product_id, description, max_quantity, selected_sku, lowest_price_30d.

### Do I need to be logged in to outdoorshop.de?

No. It only uses pages of outdoorshop.de that are reachable without signing in.

### Does it change anything on outdoorshop.de, or only read data?

It only reads. It looks things up on outdoorshop.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/outdoorshop.de/get-product
