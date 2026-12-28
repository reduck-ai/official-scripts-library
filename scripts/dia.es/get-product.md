# Get Día Spain product

Automatically get Día Spain product on dia.es. Read one product of the online supermarket of Día in Spain (dia.es) from its URL or its product code: name, price in euros, price per kilo, litre or unit, earlier price and discount when it is reduced, promotions, pictures, badges, whether it is in stock, the store's delivery promise and standard delivery charge, category path, net content, description, ingredients, storage and preparation instructions, nutrition values and manufacturer. Optional: a Spanish postcode, as stock depends on it; ships_to then names it. A price with club_price true is for members of Día's free loyalty club. Día shows no ratings and no reviews, so these fields are null. A product that does not exist fails with cause "not_found", a postcode that Día does not deliver to with cause "place_not_served". Texts are in Spanish.

- Site: dia.es
- Address: `reduck/dia.es/get-product`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dia.es/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dia.es/get-product
```

## Input

- `id` (string, optional): Día's product code (what follows /p/ in the URL), when the URL is not known, for example 608 or 504P6.
- `url` (string, optional): The product's page on dia.es, as Search Día Spain products returns it, for example https://www.dia.es/huevos-leche-y-mantequilla/leche/p/608.
- `zipCode` (string, optional): Spanish postcode to deliver to, for example 08001. Without it, the store's default place (Madrid).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: Día shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery lines of the page, with the charge and the minimum order for free delivery.
- `ships_to` (string | null, required): The postcode the page names. Null without zipCode: the page then names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The first delivery line of the page ("Pide hoy, recibe hoy"), as it writes no stock line. Null for a product out of stock, whose page shows only a disabled button: see in_stock.
- `review_count` (integer | null, required): Null: Día shows no reviews.
- `shipping_price` (number | null, required): The standard delivery charge the page shows, for a whole order. Null for a product whose price alone reaches the free delivery minimum.
- `unit` (string | null, optional): What unit_price is for, for example KILO or LITRO.
- `badges` (array, optional): The labels beside the name, for example "Mejor valorado" or "Sin gluten".
- `details` (array, optional): Facts the page lists, for example "Origen: ESPAÑA" or "Tipo de leche: Semidesnatada".
- `storage` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `nutrition` (object | null, optional): Null when the page shows none.
- `breadcrumb` (array, optional)
- `club_price` (boolean, optional): True when the price is for members of CLUB Dia, the free loyalty club.
- `list_price` (number | null, optional): The earlier price that the store gives for a reduced product. The page shows the offer only. Null when the price is not reduced.
- `promotions` (array, optional)
- `unit_price` (number | null, optional)
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `net_content` (string | null, optional): For example "Contenido neto: 320g".
- `preparation` (string | null, optional)
- `manufacturer` (string | null, optional)
- `discount_percent` (number | null, optional): The discount as the store gives it.

## FAQ

### What does "Get Día Spain product" do?

Read one product of the online supermarket of Día in Spain (dia.es) from its URL or its product code: name, price in euros, price per kilo, litre or unit, earlier price and discount when it is reduced, promotions, pictures, badges, whether it is in stock, the store's delivery promise and standard delivery charge, category path, net content, description, ingredients, storage and preparation instructions, nutrition values and manufacturer. Optional: a Spanish postcode, as stock depends on it; ships_to then names it. A price with club_price true is for members of Día's free loyalty club. Día shows no ratings and no reviews, so these fields are null. A product that does not exist fails with cause "not_found", a postcode that Día does not deliver to with cause "place_not_served". Texts are in Spanish.

### How do I automatically get Día Spain product on dia.es?

Ask an AI agent connected to Reduck to run reduck/dia.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/get-product

### Is there a dia.es API to get Día Spain product?

You do not need one. "Get Día Spain product" drives the real dia.es pages in a browser, so it works whether or not dia.es offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, unit, price, badges, images, rating, details, storage, currency, delivery, in_stock, ships_to, condition, nutrition, breadcrumb, club_price, list_price, promotions, unit_price, description, ingredients, net_content, preparation, availability, manufacturer, review_count, shipping_price, discount_percent.

### Do I need to be logged in to dia.es?

No. It only uses pages of dia.es that are reachable without signing in.

### Does it change anything on dia.es, or only read data?

It only reads. It looks things up on dia.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dia.es/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dia.es/get-product
