# Get Mercado Livre product

Automatically get Mercado Livre product on mercadolivre.com.br. Read one product of Mercado Livre Brazil (mercadolivre.com.br) from its link (a catalog /p/ page, a /up/ page or a listing page, as Search Mercado Livre products returns them) or from a listing id (MLB…). Returns the page read (url, catalog or listing id, the listing id of the offer shown), name, subtitle and condition ("Novo  |  +50 mil vendidos"), price (the price the page shows first, often the Pix price), currency, price before discount, discount percent, the price lines under it (installments, other means of payment), images, rating, review count, rating breakdown, the reviews the page shows, availability (its stock line, else its delivery line), delivery (the first delivery line, in the page's words, with its condition), shipping price (null when the line has a condition, such as a first purchase), every delivery and pickup line, seller (name, sold by, official store, sales), badges, breadcrumb, options (color, memory…) with the link of each value, features, description and returns. Without a postal code, Mercado Livre shows delivery for its default address. A link that answers 404 fails with cause "not_found". When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

- Site: mercadolivre.com.br
- Address: `reduck/mercadolivre.com.br/get-product`
- Updated: 2026-12-15 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolivre.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/get-product
```

## Input

- `id` (string, optional): A listing id, e.g. MLB5144702967 (id of Search Mercado Livre products), when no url is given.
- `url` (string, optional): The product link, e.g. https://www.mercadolivre.com.br/apple-iphone-15-128-gb-preto-distribuidor-autorizado/p/MLB1027172677 (url of Search Mercado Livre products).

## Output

- `id` (string | null, required): The catalog product or listing id of the page.
- `url` (string, required): The canonical link of the page read.
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows first, in BRL; price_subtitles say what it is for (e.g. Pix) and give the other prices.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery line, e.g. "Chegará hoje grátis R$ 0 por ser sua primeira compra"; a struck-through price is left out.
- `condition` (string | null, required): The condition the subtitle states, e.g. "Novo", "Usado", "Recondicionado".
- `availability` (string | null, required): The stock line ("Estoque disponível (+50 disponíveis)") or the out-of-stock message, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of that delivery when the line gives one price and nothing struck through; null when it gives none, or a promotional price under a condition.
- `badges` (array, optional)
- `seller` (object | null, optional)
- `item_id` (string | null, optional): The listing whose offer the page shows.
- `options` (array, optional)
- `returns` (string | null, optional)
- `reviews` (array, optional)
- `features` (array, optional)
- `subtitle` (string | null, optional): The line above the name, e.g. "Novo | +50 mil vendidos".
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `price_subtitles` (array, optional): The lines under the price, e.g. "ou R$ 3.799 em 10x R$ 379,90 sem juros".
- `delivery_options` (array, optional): Every delivery and pickup line of the page.
- `discount_percent` (number | null, optional): The page's discount label, e.g. 49 for "49% OFF".
- `rating_breakdown` (array, optional)

## FAQ

### What does "Get Mercado Livre product" do?

Read one product of Mercado Livre Brazil (mercadolivre.com.br) from its link (a catalog /p/ page, a /up/ page or a listing page, as Search Mercado Livre products returns them) or from a listing id (MLB…). Returns the page read (url, catalog or listing id, the listing id of the offer shown), name, subtitle and condition ("Novo  |  +50 mil vendidos"), price (the price the page shows first, often the Pix price), currency, price before discount, discount percent, the price lines under it (installments, other means of payment), images, rating, review count, rating breakdown, the reviews the page shows, availability (its stock line, else its delivery line), delivery (the first delivery line, in the page's words, with its condition), shipping price (null when the line has a condition, such as a first purchase), every delivery and pickup line, seller (name, sold by, official store, sales), badges, breadcrumb, options (color, memory…) with the link of each value, features, description and returns. Without a postal code, Mercado Livre shows delivery for its default address. A link that answers 404 fails with cause "not_found". When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

### How do I automatically get Mercado Livre product on mercadolivre.com.br?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/get-product

### Is there a mercadolivre.com.br API to get Mercado Livre product?

You do not need one. "Get Mercado Livre product" drives the real mercadolivre.com.br pages in a browser, so it works whether or not mercadolivre.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, badges, images, rating, seller, item_id, options, returns, reviews, currency, delivery, features, subtitle, condition, breadcrumb, list_price, description, availability, review_count, shipping_price, price_subtitles, delivery_options, discount_percent, rating_breakdown.

### Do I need to be logged in to mercadolivre.com.br?

No. It only uses pages of mercadolivre.com.br that are reachable without signing in.

### Does it change anything on mercadolivre.com.br, or only read data?

It only reads. It looks things up on mercadolivre.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolivre.com.br/get-product
