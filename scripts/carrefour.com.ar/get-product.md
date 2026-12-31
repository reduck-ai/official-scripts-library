# Get Carrefour Argentina product

Automatically get Carrefour Argentina product on carrefour.com.ar. Read one product of Carrefour Argentina (carrefour.com.ar), supermarket, electronics, home and clothing, from its link or its id: name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, price without national taxes, price per litre or kilo, promotions and badges in the site's words, interest-free installments, seller and the other sellers' offers, sizes and colours with their stock, pictures, rating, category path, description and technical data. price is what any shopper pays for one unit: the lower price of a multi-buy ("2do al 70%", "3x2") or of the Mi CRF members programme is in promotions, with its condition. With an Argentine postcode (zipCode), it also returns the home delivery to it, its price and its time, for the products whose page has a shipping calculator (mostly electronics and home sold by Carrefour); for the others these fields are null. A postcode the store does not deliver the product to gives the site's own message in delivery_message. A product out of stock has a null price and "No disponible" in availability. The page shows an average rating, without a count and without reviews. An unknown id or link fails with cause "not_found".

- Site: carrefour.com.ar
- Address: `reduck/carrefour.com.ar/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/get-product
```

## Input

- `id` (string, optional): Carrefour's product id, for example 681344 (id of Search Carrefour Argentina products).
- `sku` (string, optional): One size or colour of the product, by its sku from variants. Default: the one the page selects.
- `url` (string, optional): The product's link, as Search Carrefour Argentina products returns it, for example https://www.carrefour.com.ar/leche-descremada-uat-tregar-brik-1-l/p. Give url or id.
- `zipCode` (string, optional): An Argentine postcode of 4 digits, for example 1425, for the page's shipping calculator.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): What any shopper pays for one unit: the discounted price when the discount has no condition, else the regular price. Null when it is out of stock: its page then shows no price.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the site's words: join the Mi CRF members programme, or buy several units ("2do al 70%"). Several are joined with "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The calculator's line for zipCode: its price and its time.
- `ships_to` (string | null, required): The postcode in the page's calculator. Null when the page has none.
- `condition` (string | null, required)
- `availability` (string | null, required): "No disponible" when it is out of stock, else the first line of the page's delivery box. Null when the page draws neither.
- `review_count` (integer | null, required): Null: the page shows no count beside the rating.
- `shipping_price` (number | null, required): What the page's calculator gives for zipCode. Null without one.
- `ean` (string | null, optional)
- `sku` (string | null, optional): The size or colour that price, pictures and delivery are for.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `offers` (array, optional): Each seller that has the product, with its price.
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `variants` (array, optional): The sizes and colours. Empty for a product with none.
- `available` (boolean, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The regular price, when an unconditional discount lowers it. Null otherwise.
- `promotions` (array, optional): The promotions the page shows, in the site's words.
- `description` (string | null, optional)
- `installments` (array, optional): Interest-free installment plans.
- `rating_count` (integer | null, optional): From the shop's data: the page does not show it.
- `reference_unit` (string | null, optional)
- `reference_price` (number | null, optional): The price per reference_unit that the page shows.
- `delivery_message` (string | null, optional): What the calculator says when it has no delivery to zipCode.
- `price_without_taxes` (number | null, optional)

## FAQ

### What does "Get Carrefour Argentina product" do?

Read one product of Carrefour Argentina (carrefour.com.ar), supermarket, electronics, home and clothing, from its link or its id: name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, price without national taxes, price per litre or kilo, promotions and badges in the site's words, interest-free installments, seller and the other sellers' offers, sizes and colours with their stock, pictures, rating, category path, description and technical data. price is what any shopper pays for one unit: the lower price of a multi-buy ("2do al 70%", "3x2") or of the Mi CRF members programme is in promotions, with its condition. With an Argentine postcode (zipCode), it also returns the home delivery to it, its price and its time, for the products whose page has a shipping calculator (mostly electronics and home sold by Carrefour); for the others these fields are null. A postcode the store does not deliver the product to gives the site's own message in delivery_message. A product out of stock has a null price and "No disponible" in availability. The page shows an average rating, without a count and without reviews. An unknown id or link fails with cause "not_found".

### How do I automatically get Carrefour Argentina product on carrefour.com.ar?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/get-product

### Is there a carrefour.com.ar API to get Carrefour Argentina product?

You do not need one. "Get Carrefour Argentina product" drives the real carrefour.com.ar pages in a browser, so it works whether or not carrefour.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, sku, url, zipCode.

### What does it return?

It returns id, ean, sku, url, name, brand, price, badges, coupon, images, offers, rating, seller, category, currency, delivery, ships_to, variants, available, condition, attributes, breadcrumb, list_price, promotions, description, availability, installments, rating_count, review_count, reference_unit, shipping_price, reference_price, delivery_message, price_without_taxes.

### Do I need to be logged in to carrefour.com.ar?

No. It only uses pages of carrefour.com.ar that are reachable without signing in.

### Does it change anything on carrefour.com.ar, or only read data?

It only reads. It looks things up on carrefour.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.com.ar/get-product
