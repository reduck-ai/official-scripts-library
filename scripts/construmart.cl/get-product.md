# Get Construmart product

Automatically get Construmart product on construmart.cl. Fetch one product of construmart.cl (Chile, building materials and tools) by its link or its SKU: name, brand, price, price before a discount, coupon (a lower price per unit from a quantity), price per m² for floors, price per unit of measure, volume price, pictures, stock line, stock for delivery and for pickup, summary, description and technical sheet. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Prices are in Chilean pesos; a product out of stock shows no price. Construmart shows no ratings, reviews or delivery price. A link or a SKU with no product fails with an error that says so.

- Site: construmart.cl
- Address: `reduck/construmart.cl/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/construmart.cl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/construmart.cl/get-product
```

## Input

- `sku` (string, optional): The product's SKU, such as 254399. Give url or sku.
- `url` (string, optional): The link of the product on construmart.cl. Give url or sku.
- `store` (string, optional): The Construmart shop whose prices and stock to show, by its name in the site's shop picker. Construmart shows no price without one. One of: LAS REJAS, LAS CONDES, LA FLORIDA, BUIN ERRAZURIZ, BUIN RODRIGUEZ, MELIPILLA, CAMINO MELIPILLA, COLINA, DEPARTAMENTAL, PEÑAFLOR (Santiago region), ARICA, IQUIQUE, ANTOFAGASTA, CALAMA, COPIAPO, OVALLE, LA SERENA, EL BELLOTO, LLO-LLEO, RANCAGUA, LINARES, CURICO, MOLINA, TALCA, CHILLAN, LOS ANGELES, TALCAHUANO, HUALPÉN, SAN PEDRO DE LA PAZ, TEMUCO, OSORNO, PUERTO MONTT.

## Output

- `sku` (string | null, required): The product's SKU.
- `url` (string, required): The product's page.
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay for one unit (one box, for a floor sold by m²), in the shop. Null when the page shows none, as for a product out of stock.
- `store` (string, required)
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: a lower price per unit from a quantity (PRECIO POR VOLUMEN -3% DESDE 15 UNIDADES $5.519 c/u). price never includes it. Null when the page shows none.
- `images` (array, required): Pictures of the product, main one first.
- `rating` (number | null, required): Null: Construmart shows no rating.
- `summary` (string | null, required)
- `currency` (string | null, required): CLP. Null when price is null.
- `delivery` (string | null, required): The line that says the shop has stock to deliver, in the page's words. Null when the page shows none.
- `ships_to` (string | null, required): The shop the page names: its prices and its stock are for this shop.
- `condition` (string | null, required): Null: Construmart states none.
- `attributes` (array, required): The technical sheet (Ficha técnica).
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price before the discount. Null when the product is not reduced.
- `unit_price` (string | null, required): The price per unit of measure as the page writes it, such as $228 por kg.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line, in the page's words.
- `badge_images` (array, required): The badges drawn on the picture, which the site has only as pictures (a web-only price, a volume discount, a new product).
- `price_per_m2` (number | null, required): For a product that the page also prices by m².
- `review_count` (integer | null, required): Null: Construmart shows no review.
- `volume_price` (object | null, required): The price of each unit from a quantity (PRECIO POR VOLUMEN). Null when the page offers none.
- `stock_details` (array | null, required): The shop's stock for delivery and for pickup, in the page's words. Empty when it has none, null when the site did not answer.
- `discount_label` (string | null, required): As the page writes it, such as -30%.
- `shipping_price` (number | null, required): Null: Construmart shows no delivery price before the checkout.
- `list_price_per_m2` (number | null, required): The price per m² before the discount.

## FAQ

### What does "Get Construmart product" do?

Fetch one product of construmart.cl (Chile, building materials and tools) by its link or its SKU: name, brand, price, price before a discount, coupon (a lower price per unit from a quantity), price per m² for floors, price per unit of measure, volume price, pictures, stock line, stock for delivery and for pickup, summary, description and technical sheet. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Prices are in Chilean pesos; a product out of stock shows no price. Construmart shows no ratings, reviews or delivery price. A link or a SKU with no product fails with an error that says so.

### How do I automatically get Construmart product on construmart.cl?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/get-product

### Is there a construmart.cl API to get Construmart product?

You do not need one. "Get Construmart product" drives the real construmart.cl pages in a browser, so it works whether or not construmart.cl offers an API for this.

### What information do I need to provide?

Optional: sku, url, store.

### What does it return?

It returns sku, url, name, brand, price, store, coupon, images, rating, summary, currency, delivery, ships_to, condition, attributes, breadcrumb, list_price, unit_price, description, availability, badge_images, price_per_m2, review_count, volume_price, stock_details, discount_label, shipping_price, list_price_per_m2.

### Do I need to be logged in to construmart.cl?

No. It only uses pages of construmart.cl that are reachable without signing in.

### Does it change anything on construmart.cl, or only read data?

It only reads. It looks things up on construmart.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/construmart.cl/get-product
