# Get Coto product

Automatically get Coto product on coto.com.ar. Read one product of Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, from its link or its id: name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, promotions in the site's words, installments, price per litre or kilo, every picture, category path, description and characteristics. price is what any shopper pays for one unit. coupon says how to pay less, in the site's words: buy several units ("Llevando 2 70% 2da $4.718,99"), or be a member of the Comunidad programme, sometimes in one payment; promotions gives the same offers in detail. A product out of stock has a null price and the site's own line in availability. Only appliances show how they can be delivered; for other products in stock, availability and delivery are null, and available says whether the product can be ordered. Prices are those Coto shows to a visitor who is not signed in; a delivery address can only be chosen in an account. Coto shows no ratings or reviews. An unknown id fails with cause "not_found".

- Site: coto.com.ar
- Address: `reduck/coto.com.ar/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coto.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/get-product
```

## Input

- `id` (string, optional): Coto's product id or PLU, for example 00251876 (id of Search Coto products).
- `url` (string, optional): The product's link, as Search Coto products returns it, for example https://www.coto.com.ar/productos/leche-…-1l-/_/R-00251876-00251876-200. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): What any shopper pays for one unit (or one kilo): the discounted price when the discount has no condition, else the regular price. Null when the product is out of stock: its page then shows no price.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and the price of each unit then, in the site's words with its condition, for example "Llevando 2 70% 2da $4.718,99 (No acumulable con otras promos)" (buy 2) or "1 Pago 20% Con COMUNIDAD pagas $615.999,20 (No acumulable con otras promos)" (members of the Comunidad programme, in one payment). Several are separated by "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: Coto shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line. Null when the page shows none.
- `ships_to` (string | null, required): Null: the page names no place to a visitor who is not signed in.
- `condition` (string | null, required)
- `availability` (string | null, required): The site's line when the product is out of stock, else its first delivery option. Null when the page draws neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `available` (boolean, optional): Whether the page offers to add the product to the cart.
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The regular price, when an unconditional discount lowers it. Null otherwise.
- `promotions` (array, optional): The discounts the page shows, in the site's words.
- `description` (string | null, optional)
- `installments` (array, optional): Interest-free installment plans.
- `reference_unit` (string | null, optional): For example "1 Litro".
- `reference_price` (number | null, optional): The price per reference_unit, computed by the shop.
- `delivery_options` (array, optional): The ways to receive the product that the page lists, for example "Envío a domicilio" and "Retiro en sucursal".
- `price_without_taxes` (number | null, optional)

## FAQ

### What does "Get Coto product" do?

Read one product of Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, from its link or its id: name, brand, barcode, price in Argentine pesos, the regular price when a discount lowers it, promotions in the site's words, installments, price per litre or kilo, every picture, category path, description and characteristics. price is what any shopper pays for one unit. coupon says how to pay less, in the site's words: buy several units ("Llevando 2 70% 2da $4.718,99"), or be a member of the Comunidad programme, sometimes in one payment; promotions gives the same offers in detail. A product out of stock has a null price and the site's own line in availability. Only appliances show how they can be delivered; for other products in stock, availability and delivery are null, and available says whether the product can be ordered. Prices are those Coto shows to a visitor who is not signed in; a delivery address can only be chosen in an account. Coto shows no ratings or reviews. An unknown id fails with cause "not_found".

### How do I automatically get Coto product on coto.com.ar?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/get-product

### Is there a coto.com.ar API to get Coto product?

You do not need one. "Get Coto product" drives the real coto.com.ar pages in a browser, so it works whether or not coto.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, coupon, images, rating, currency, delivery, ships_to, available, condition, attributes, breadcrumb, list_price, promotions, description, availability, installments, review_count, reference_unit, shipping_price, reference_price, delivery_options, price_without_taxes.

### Do I need to be logged in to coto.com.ar?

No. It only uses pages of coto.com.ar that are reachable without signing in.

### Does it change anything on coto.com.ar, or only read data?

It only reads. It looks things up on coto.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coto.com.ar/get-product
