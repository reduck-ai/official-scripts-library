# Get O Boticário product

Automatically get O Boticário product on boticario.com.br. Read one product of boticario.com.br (O Boticário's store in Brazil) from its page URL, as Search O Boticário products returns it: sku, GTIN, name, brand, price, coupon (what to do to pay less, with its code and condition: a first-purchase code, buying several, the loyalty programme), member offer, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, its other colours or sizes, rating and review count with the reviews the page shows, and the seller. Give zipCode, a Brazilian postal code (CEP), to get the delivery and store pickup options there, with their time and cost: without it, the page shows none, and delivery and shipping_price are null. A product out of stock is returned with its price and "Produto indisponível" as its availability. A postal code that does not exist, a link that leads to another page than a product page, or a product that is gone ends the run with an error that says so.

- Site: boticario.com.br
- Address: `reduck/boticario.com.br/get-product`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boticario.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.boticario.com.br/produto/body-splash-desodorante-colonia-nativa-spa-jasmim-sambac-200ml/ (the url of a search result).
- `zipCode` (string, optional): Brazilian postal code (CEP) to deliver to, e.g. "01310-100". Give it to get delivery, shipping_price and availability: the page shows them for a postal code only.

## Output

- `sku` (string, required): The product code the page shows (Cod).
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price anyone pays, without the coupon. When the page draws a lower price for loyalty members, that one is in member_offer.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition: type a code ("10% OFF na sua 1° compra - Válido apenas para primeira compra, neste produto - BEMVINDO10 - …"), use a coupon of the site's coupons page ("ESCOLHA SEU CUPOM"), buy several ("15% OFF EM 2 OU +"), be a loyalty member ("R$ 121,80 no fidelidade"). Several are separated by "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first home delivery option for zipCode, with its time and cost, e.g. "Normal até 2 dias úteis R$ 11,90". Null without zipCode, or when none is offered.
- `ships_to` (string | null, required): The postal code the page names as the delivery place, e.g. "01310-100". Null when zipCode is omitted: the page then names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): "Produto indisponível" when the product is out of stock, else the first pickup or delivery line for zipCode, e.g. "Retire em até 3 horas". Null when the product is on sale and zipCode is omitted: the page then shows no such line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of the option in delivery, 0 when it is free. Null without zipCode, or when no delivery is offered.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional): False when the page says the product is unavailable, true when it can be bought, for zipCode when it is given.
- `variants` (array, optional): The colours or sizes of the product, the one of this page included, each with its own page. Empty when there is only one.
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows none.
- `description` (string | null, optional)
- `installments` (string | null, optional): e.g. "4x R$ 21,98".
- `member_offer` (string | null, optional): The price for members of the loyalty programme, as the page writes it, e.g. "R$ 121,80 no fidelidade". discount_label is then the discount of that price. Null when there is none.
- `discount_label` (string | null, optional): e.g. "-20%".
- `delivery_options` (array, optional): Every delivery and store pickup option the page lists for zipCode.

## FAQ

### What does "Get O Boticário product" do?

Read one product of boticario.com.br (O Boticário's store in Brazil) from its page URL, as Search O Boticário products returns it: sku, GTIN, name, brand, price, coupon (what to do to pay less, with its code and condition: a first-purchase code, buying several, the loyalty programme), member offer, list price (struck-through) and discount label, installments line, badges, gallery pictures, stock, its other colours or sizes, rating and review count with the reviews the page shows, and the seller. Give zipCode, a Brazilian postal code (CEP), to get the delivery and store pickup options there, with their time and cost: without it, the page shows none, and delivery and shipping_price are null. A product out of stock is returned with its price and "Produto indisponível" as its availability. A postal code that does not exist, a link that leads to another page than a product page, or a product that is gone ends the run with an error that says so.

### How do I automatically get O Boticário product on boticario.com.br?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product

### Is there a boticario.com.br API to get O Boticário product?

You do not need one. "Get O Boticário product" drives the real boticario.com.br pages in a browser, so it works whether or not boticario.com.br offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns sku, url, gtin, name, brand, price, badges, coupon, images, rating, seller, reviews, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, installments, member_offer, review_count, discount_label, shipping_price, delivery_options.

### Do I need to be logged in to boticario.com.br?

No. It only uses pages of boticario.com.br that are reachable without signing in.

### Does it change anything on boticario.com.br, or only read data?

It only reads. It looks things up on boticario.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boticario.com.br/get-product
