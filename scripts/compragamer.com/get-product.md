# Get CompraGamer product

Automatically get CompraGamer product on compragamer.com. Read one CompraGamer (Argentina) product from its URL or its id: name, brand, category path, SKU, its best price in Argentine pesos (paid by bank deposit or transfer) with the struck-through price when the page shows a discount, the price with other payment methods, the price without national taxes, the stock line, if it can be added to the cart, the warranty, all its pictures and its specifications by section. On a used or open-box product, condition is Outlet and description gives its state. zipCode sets the delivery place, by an Argentine postal code of 4 digits: delivery is then the page's delivery line, and ships_to names the place. Without it, CompraGamer names no place and gives no delivery date. CompraGamer shows no coupons, ratings, reviews or delivery price. A product that CompraGamer no longer sells, or sells only inside a built PC, or a postal code it does not know, fails with an error.

- Site: compragamer.com
- Address: `reduck/compragamer.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/compragamer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product
```

## Input

- `id` (integer, optional): CompraGamer's product id (the id of search-products), e.g. 7738. Give url or id.
- `url` (string, optional): The product page, e.g. https://compragamer.com/producto/Mouse_Logitech_G305_Wireless_2_4Ghz_Lightspeed_Hero_Black_99g_250Hs_7738 (the url of search-products).
- `zipCode` (string, optional): Delivery postal code in Argentina, in 4 digits, e.g. "5000" (Córdoba) or "1414" (CABA). Omit it and CompraGamer names no delivery place and gives no delivery date.

## Output

- `id` (integer, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Mejor precio: the price paid by bank deposit or transfer.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words. Null: a CompraGamer product page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: CompraGamer shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page for the place of ships_to, e.g. "Llega entre el 30 de dic. y el 4 de ene.". Null when the page only asks for a postal code.
- `ships_to` (string | null, required): The delivery place as CompraGamer's header names it, e.g. "5000 - Cordoba". Null without zipCode: the site then names none.
- `condition` (string | null, required): "Outlet" on an outlet product (used, or its box opened): description then gives its state. Null when the page shows no condition, as for a new product.
- `availability` (string | null, required): The stock line of the page, e.g. "Stock disponible". Null when the page shows none: can_add_to_cart then says if the product can be bought.
- `review_count` (integer | null, required): Null: CompraGamer shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows a delivery date, never a delivery price.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `warranty` (string | null, optional): The warranty line, e.g. "Garantía - 12 meses".
- `categories` (array, optional): The category path of the page, e.g. ["Periféricos", "Mouses"].
- `list_price` (number | null, optional): The struck-through price above the best price, when the page shows one.
- `description` (string | null, optional): The text of the page about the product, one line each. On an outlet product, its state, e.g. "Producto de Outlet", "Caja abierta", "Leves marcas de uso". Null when the page has none.
- `specifications` (array, optional)
- `can_add_to_cart` (boolean | null, optional): False when the page's cart button is disabled: CompraGamer cannot sell the product now.
- `other_payment_price` (number | null, optional): Otros medios de pago: the price paid by card or in instalments.
- `price_without_taxes` (number | null, optional): Precio s/imp. nac.: the best price without national taxes.

## FAQ

### What does "Get CompraGamer product" do?

Read one CompraGamer (Argentina) product from its URL or its id: name, brand, category path, SKU, its best price in Argentine pesos (paid by bank deposit or transfer) with the struck-through price when the page shows a discount, the price with other payment methods, the price without national taxes, the stock line, if it can be added to the cart, the warranty, all its pictures and its specifications by section. On a used or open-box product, condition is Outlet and description gives its state. zipCode sets the delivery place, by an Argentine postal code of 4 digits: delivery is then the page's delivery line, and ships_to names the place. Without it, CompraGamer names no place and gives no delivery date. CompraGamer shows no coupons, ratings, reviews or delivery price. A product that CompraGamer no longer sells, or sells only inside a built PC, or a postal code it does not know, fails with an error.

### How do I automatically get CompraGamer product on compragamer.com?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product

### Is there a compragamer.com API to get CompraGamer product?

You do not need one. "Get CompraGamer product" drives the real compragamer.com pages in a browser, so it works whether or not compragamer.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, coupon, images, rating, currency, delivery, ships_to, warranty, condition, categories, list_price, description, availability, review_count, shipping_price, specifications, can_add_to_cart, other_payment_price, price_without_taxes.

### Do I need to be logged in to compragamer.com?

No. It only uses pages of compragamer.com that are reachable without signing in.

### Does it change anything on compragamer.com, or only read data?

It only reads. It looks things up on compragamer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/compragamer.com/get-product
