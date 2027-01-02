# Get Coppel product

Automatically get Coppel product on coppel.com. Read one product of coppel.com (Mexico) from its page URL, as search-products returns it. Returns its id, SKU, name, brand, price and price before discount in MXN, badges, seller, the Coppel credit installment, its sizes or other options, the other sellers the page lists with their prices, its pictures, its stock line and its delivery line as the page writes them, the delivery city the page names, its specifications and description. Coppel shows no rating and no coupon on its products, so rating, review_count and coupon are null. A link to a product that no longer exists fails with a not_found error.

- Site: coppel.com
- Address: `reduck/coppel.com/get-product`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com/get-product
```

## Input

- `url` (string, required): The product page URL, e.g. https://www.coppel.com/pdp/lavadora-mabe-automatica-lma79114vbak0-19-kg-blanca-pm-6648473, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Precio de contado, in MXN.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves. Null when the page shows none: Coppel's product pages show no coupon, and price already holds the discount of an Oferta.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery block in the page's words, e.g. "Envío gratis* · *Dependerá del domicilio de entrega · Recíbelo entre 2 y 7 días hábiles".
- `ships_to` (string | null, required): The delivery city the page's header names, e.g. "Ciudad de entrega: IZTAPALAPA,CIUDAD DE MEXICO". Null when it names none (the header asks "Elige tu ciudad de entrega").
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Coppel writes free delivery with an asterisk that makes it depend on the address.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `specs` (array, optional)
- `badges` (array, optional)
- `offers` (array, optional): The sellers of this product, as the page lists them under "Otras opciones de compra", the one of price included. Empty when the page lists none.
- `seller` (string | null, optional)
- `variants` (array, optional): The options the page lets the shopper pick, such as each size. Empty when there is nothing to pick.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional): The description as HTML, as the page holds it.
- `installment` (object | null, optional)
- `store_pickup` (boolean | null, optional)
- `ships_to_home` (boolean | null, optional)

## FAQ

### What does "Get Coppel product" do?

Read one product of coppel.com (Mexico) from its page URL, as search-products returns it. Returns its id, SKU, name, brand, price and price before discount in MXN, badges, seller, the Coppel credit installment, its sizes or other options, the other sellers the page lists with their prices, its pictures, its stock line and its delivery line as the page writes them, the delivery city the page names, its specifications and description. Coppel shows no rating and no coupon on its products, so rating, review_count and coupon are null. A link to a product that no longer exists fails with a not_found error.

### How do I automatically get Coppel product on coppel.com?

Ask an AI agent connected to Reduck to run reduck/coppel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/get-product

### Is there a coppel.com API to get Coppel product?

You do not need one. "Get Coppel product" drives the real coppel.com pages in a browser, so it works whether or not coppel.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, brand, price, specs, badges, coupon, images, offers, rating, seller, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, description, installment, availability, review_count, store_pickup, ships_to_home, shipping_price.

### Do I need to be logged in to coppel.com?

No. It only uses pages of coppel.com that are reachable without signing in.

### Does it change anything on coppel.com, or only read data?

It only reads. It looks things up on coppel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com/get-product
