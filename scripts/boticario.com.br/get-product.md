# Get O Boticário product

Automatically get O Boticário product on boticario.com.br. Read one product of boticario.com.br (O Boticário's store in Brazil) from its page URL, as Search O Boticário products returns it: sku, GTIN, name, brand, price, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, rating and review count with the reviews the page shows, and the seller. The page gives delivery only after a postal code is entered, so delivery and shipping_price are null. A link that leads to another page than a product page, or to a product that is gone, ends the run with an error that names the page.

- Site: boticario.com.br
- Address: `reduck/boticario.com.br/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boticario.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.boticario.com.br/produto/body-splash-desodorante-colonia-nativa-spa-jasmim-sambac-200ml/ (the url of a search result).

## Output

- `sku` (string, required): The product code the page shows (Cod).
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows delivery only for a postal code.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): Null: the page shows no stock or delivery line before a postal code is entered.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows delivery only for a postal code.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional): Whether the page's data marks the product in stock.
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows none.
- `description` (string | null, optional)
- `installments` (string | null, optional): e.g. "4x R$ 21,98".
- `discount_label` (string | null, optional): e.g. "-20%".

## FAQ

### What does "Get O Boticário product" do?

Read one product of boticario.com.br (O Boticário's store in Brazil) from its page URL, as Search O Boticário products returns it: sku, GTIN, name, brand, price, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, rating and review count with the reviews the page shows, and the seller. The page gives delivery only after a postal code is entered, so delivery and shipping_price are null. A link that leads to another page than a product page, or to a product that is gone, ends the run with an error that names the page.

### How do I automatically get O Boticário product on boticario.com.br?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product

### Is there a boticario.com.br API to get O Boticário product?

You do not need one. "Get O Boticário product" drives the real boticario.com.br pages in a browser, so it works whether or not boticario.com.br offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, gtin, name, brand, price, badges, images, rating, seller, reviews, currency, delivery, in_stock, condition, list_price, description, availability, installments, review_count, discount_label, shipping_price.

### Do I need to be logged in to boticario.com.br?

No. It only uses pages of boticario.com.br that are reachable without signing in.

### Does it change anything on boticario.com.br, or only read data?

It only reads. It looks things up on boticario.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boticario.com.br/get-product
