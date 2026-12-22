# Get Coppel product

Automatically get Coppel product on coppel.com. Read one product of coppel.com (Mexico) from its page URL, as search-products returns it. Returns its id, SKU, name, brand, price and price before discount in MXN, badges, seller, the Coppel credit installment, its pictures, its stock line and its delivery line as the page writes them, its specifications and description. Coppel shows no rating on its products, so rating and review_count are null. A link to a product that no longer exists fails with a not_found error.

- Site: coppel.com
- Address: `reduck/coppel.com/get-product`
- Updated: 2026-12-21 (v5)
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
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery block in the page's words, e.g. "Envío gratis* · *Dependerá del domicilio de entrega · Recíbelo entre 2 y 7 días hábiles".
- `ships_to` (string | null, required): The delivery city the page's header names. Null when none is picked (the header asks "Elige tu ciudad de entrega").
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Coppel writes free delivery with an asterisk that makes it depend on the address.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `specs` (array, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional): The description as HTML, as the page holds it.
- `installment` (object | null, optional)
- `store_pickup` (boolean | null, optional)
- `ships_to_home` (boolean | null, optional)

## FAQ

### What does "Get Coppel product" do?

Read one product of coppel.com (Mexico) from its page URL, as search-products returns it. Returns its id, SKU, name, brand, price and price before discount in MXN, badges, seller, the Coppel credit installment, its pictures, its stock line and its delivery line as the page writes them, its specifications and description. Coppel shows no rating on its products, so rating and review_count are null. A link to a product that no longer exists fails with a not_found error.

### How do I automatically get Coppel product on coppel.com?

Ask an AI agent connected to Reduck to run reduck/coppel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/get-product

### Is there a coppel.com API to get Coppel product?

You do not need one. "Get Coppel product" drives the real coppel.com pages in a browser, so it works whether or not coppel.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, brand, price, specs, badges, images, rating, seller, currency, delivery, ships_to, condition, breadcrumb, list_price, description, installment, availability, review_count, store_pickup, ships_to_home, shipping_price.

### Do I need to be logged in to coppel.com?

No. It only uses pages of coppel.com that are reachable without signing in.

### Does it change anything on coppel.com, or only read data?

It only reads. It looks things up on coppel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com/get-product
