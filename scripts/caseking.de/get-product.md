# Get Caseking product

Automatically get Caseking product on caseking.de. Read one product of caseking.de, the German PC hardware shop, from its URL or its article number (LUNA-071, as Search Caseking products returns it). Returns its id, name, url, brand, EAN, price and list_price (the struck-through price of a reduced item) in EUR, availability as the page writes it (Auf Lager, Vorbestellung with its date), the shipping line, images, badges, breadcrumb, short description, rating, review_count and the reviews the page shows. A product that does not exist fails with cause "not_found". When Caseking refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: caseking.de
- Address: `reduck/caseking.de/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/caseking.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product
```

## Input

- `id` (string, optional): Caseking's article number, e.g. LUNA-071 (the id of Search Caseking products). Give url or id.
- `url` (string, optional): The product's page on caseking.de, e.g. https://www.caseking.de/noctua-nf-s12a-pwm-chromax.black.swap-luefter-120mm/LUNA-071.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line outside a tooltip.
- `condition` (string | null, required): The grade of a B-Ware (second-hand) item as its badge writes it, e.g. "Outlet A1". Null on a new item.
- `availability` (string | null, required): The stock line, e.g. "Auf Lager" or "Vorbestellung Voraussichtlich verfügbar ab 23.12.2026".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives only a starting shipping price (ab 4,99€), which depends on the order.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `stock_status` (string | null, optional)
- `shipping_note` (string | null, optional): The line under the price, e.g. "Inkl. MwSt., zzgl. Versandkosten ab 4,99€".
- `list_price_text` (string | null, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Caseking product" do?

Read one product of caseking.de, the German PC hardware shop, from its URL or its article number (LUNA-071, as Search Caseking products returns it). Returns its id, name, url, brand, EAN, price and list_price (the struck-through price of a reduced item) in EUR, availability as the page writes it (Auf Lager, Vorbestellung with its date), the shipping line, images, badges, breadcrumb, short description, rating, review_count and the reviews the page shows. A product that does not exist fails with cause "not_found". When Caseking refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Caseking product on caseking.de?

Ask an AI agent connected to Reduck to run reduck/caseking.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product

### Is there a caseking.de API to get Caseking product?

You do not need one. "Get Caseking product" drives the real caseking.de pages in a browser, so it works whether or not caseking.de offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, reviews, currency, delivery, condition, breadcrumb, list_price, price_text, availability, review_count, stock_status, shipping_note, shipping_price, list_price_text, short_description.

### Do I need to be logged in to caseking.de?

No. It only uses pages of caseking.de that are reachable without signing in.

### Does it change anything on caseking.de, or only read data?

It only reads. It looks things up on caseking.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/caseking.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/caseking.de/get-product
