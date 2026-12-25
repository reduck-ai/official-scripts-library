# Get Eudora product

Automatically get Eudora product on eudora.com.br. Read one product of eudora.com.br (Eudora's store in Brazil) from its page URL, as Search Eudora products returns it: sku, GTIN, name, brand, price, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, its other colours or sizes, short and full description, characteristics, rating and review count with the reviews the page shows, and the seller. Give zipCode, a Brazilian postal code (CEP), to get the delivery and store pickup options there, with their time and cost: without it, the page shows none, and delivery and shipping_price are null. A product out of stock is returned with its price and "Produto indisponível" as its availability. A postal code that does not exist, a link that leads to another page than a product page, or a product that is gone ends the run with an error that says so.

- Site: eudora.com.br
- Address: `reduck/eudora.com.br/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eudora.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.eudora.com.br/produto/diva-esplendida-desodorante-colonia-100ml/ (the url of a search result).
- `zipCode` (string, optional): Brazilian postal code (CEP) to deliver to, e.g. "01310-100". Give it to get delivery, shipping_price and availability: the page shows them for a postal code only.

## Output

- `sku` (string, required): The product code the page shows (Cod).
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first home delivery option for zipCode, with its time and cost, e.g. "Normal até 2 dias úteis Grátis". Null without zipCode, or when none is offered.
- `ships_to` (string | null, required): The postal code the page names as the delivery place, e.g. "01310-100". Null when zipCode is omitted: the page then names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): "Produto indisponível" when the product is out of stock, else the first pickup or delivery line for zipCode, e.g. "Retire em até 3 horas". Null when the product is on sale and zipCode is omitted: the page then shows no such line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of the option in delivery, 0 when it is free. Null without zipCode, or when no delivery is offered.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `details` (string | null, optional): The full description of the product.
- `reviews` (array, optional): The latest reviews, as the page first shows them.
- `in_stock` (boolean | null, optional): False when the page says the product is unavailable, true when it can be bought, for zipCode when it is given.
- `variants` (array, optional): The colours or sizes of the product, the one of this page included, each with its own page. Empty when there is only one.
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows none.
- `description` (string | null, optional)
- `installments` (string | null, optional): e.g. "10x R$ 15,49".
- `discount_label` (string | null, optional): e.g. "-20%".
- `characteristics` (array, optional)
- `delivery_options` (array, optional): Every delivery and store pickup option the page lists for zipCode.

## FAQ

### What does "Get Eudora product" do?

Read one product of eudora.com.br (Eudora's store in Brazil) from its page URL, as Search Eudora products returns it: sku, GTIN, name, brand, price, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, its other colours or sizes, short and full description, characteristics, rating and review count with the reviews the page shows, and the seller. Give zipCode, a Brazilian postal code (CEP), to get the delivery and store pickup options there, with their time and cost: without it, the page shows none, and delivery and shipping_price are null. A product out of stock is returned with its price and "Produto indisponível" as its availability. A postal code that does not exist, a link that leads to another page than a product page, or a product that is gone ends the run with an error that says so.

### How do I automatically get Eudora product on eudora.com.br?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/get-product

### Is there a eudora.com.br API to get Eudora product?

You do not need one. "Get Eudora product" drives the real eudora.com.br pages in a browser, so it works whether or not eudora.com.br offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns sku, url, gtin, name, brand, price, badges, images, rating, seller, details, reviews, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, installments, review_count, discount_label, shipping_price, characteristics, delivery_options.

### Do I need to be logged in to eudora.com.br?

No. It only uses pages of eudora.com.br that are reachable without signing in.

### Does it change anything on eudora.com.br, or only read data?

It only reads. It looks things up on eudora.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eudora.com.br/get-product
