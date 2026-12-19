# Get Carrefour Spain product

Automatically get Carrefour Spain product on carrefour.es. Read one Carrefour.es product page, supermarket or non-food, from its link (as Search Carrefour Spain products returns it): id, barcode, name, brand, price in euros with the struck-through price, unit price, pictures, availability, delivery line and the delivery options with their price, shipping price, rating and review count (supermarket products; non-food pages show only the seller's rating), seller with its rating, badges (for example Super Precio, 3x2), category path, description and every offer of the page. A supermarket product is delivered in the store's time slots: its delivery line is the first free slot, and its shipping price is null because it depends on the basket. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). A link to no product fails with cause "not_found". When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

- Site: carrefour.es
- Address: `reduck/carrefour.es/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.es/get-product
```

## Input

- `url` (string, required): The product's carrefour.es link, ending in /p, e.g. https://www.carrefour.es/supermercado/leche-semidesnatada-carrefour-brik-1-l/R-521007071/p.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in euros: for non-food, the first offer's.
- `images` (array, required)
- `rating` (number | null, required): Average product rating out of 5. Null when nobody rated it and on non-food pages, which show only the seller's rating.
- `currency` (string, required)
- `delivery` (string | null, required): The home delivery line, e.g. "del 28 al 30 de Diciembre 5-7 días GRATIS", or for a supermarket product the first free time slot.
- `condition` (string | null, required): Always null: the pages show no condition.
- `availability` (string | null, required): The first delivery line of the page. Null for a supermarket product out of stock, whose page shows only a disabled button.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What the delivery line adds to price: 0 when it says GRATIS. Null for supermarket products (it depends on the basket).
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `offers` (array, optional): Every offer of a non-food page, first one shown first. Empty for supermarket products.
- `seller` (string | null, optional)
- `catalog` (string, optional): food (supermarket) or nonFood.
- `in_stock` (boolean | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `description` (string | null, optional)
- `seller_rating` (number | null, optional): The marketplace seller's stars, out of 5.
- `sell_pack_unit` (integer | null, optional)
- `delivery_options` (array, optional)
- `unit_price_label` (string | null, optional): e.g. "0,83 €/l". Supermarket products only.
- `seller_review_count` (integer | null, optional)

## FAQ

### What does "Get Carrefour Spain product" do?

Read one Carrefour.es product page, supermarket or non-food, from its link (as Search Carrefour Spain products returns it): id, barcode, name, brand, price in euros with the struck-through price, unit price, pictures, availability, delivery line and the delivery options with their price, shipping price, rating and review count (supermarket products; non-food pages show only the seller's rating), seller with its rating, badges (for example Super Precio, 3x2), category path, description and every offer of the page. A supermarket product is delivered in the store's time slots: its delivery line is the first free slot, and its shipping price is null because it depends on the basket. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). A link to no product fails with cause "not_found". When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

### How do I automatically get Carrefour Spain product on carrefour.es?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/get-product

### Is there a carrefour.es API to get Carrefour Spain product?

You do not need one. "Get Carrefour Spain product" drives the real carrefour.es pages in a browser, so it works whether or not carrefour.es offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, offers, rating, seller, catalog, currency, delivery, in_stock, condition, breadcrumb, list_price, description, availability, review_count, seller_rating, sell_pack_unit, shipping_price, delivery_options, unit_price_label, seller_review_count.

### Do I need to be logged in to carrefour.es?

No. It only uses pages of carrefour.es that are reachable without signing in.

### Does it change anything on carrefour.es, or only read data?

It only reads. It looks things up on carrefour.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.es/get-product
