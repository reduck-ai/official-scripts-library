# Get Caseking product

Automatically get Caseking product on caseking.de. Read one product of caseking.de, the German PC hardware shop, from its URL or its article number (LUNA-071, as Search Caseking products returns it). Returns its id, name, url, brand, EAN, price and list_price (the struck-through price of a reduced item) in EUR, coupon (a voucher or code that lowers the price further, null when the page shows none), promotions (the promotion boxes of the page, such as a game that comes with a mainboard), gift (the free gift and its value), availability as the page writes it (Auf Lager, Vorbestellung with its date, or that it is no longer available), the shipping line, images, badges, breadcrumb, short description, rating, review_count and the reviews the page shows. country sets the delivery country, from those Caseking delivers to: the price then holds that country's VAT, and shipping_price is what the cart asks to ship the product there. Caseking takes a country only with an item in the cart, so the run puts one in, then takes it out again. ships_to names the country the price is for, Germany by default. A product that does not exist fails with cause "not_found".

- Site: caseking.de
- Address: `reduck/caseking.de/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/caseking.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product
```

## Input

- `id` (string, optional): Caseking's article number, e.g. LUNA-071 (the id of Search Caseking products). Give url or id.
- `url` (string, optional): The product's page on caseking.de, e.g. https://www.caseking.de/noctua-nf-s12a-pwm-chromax.black.swap-luefter-120mm/LUNA-071.html.
- `country` (string, optional): The country to deliver to, as a code (NL, AT, FR), from the list of delivery countries (Lieferland) in Caseking's cart. The price then holds that country's VAT, and shipping_price is given. Default: the country Caseking sets, Germany. A country it does not deliver to fails with the list of those it does.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price (use a voucher or a code) and what it saves, in the page's words. price never includes it. With several, all of them, parted by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line outside a tooltip.
- `ships_to` (string | null, required): The delivery country the price is for, as Caseking writes it, e.g. "Deutschland" or "Niederlande". Null when the page names none.
- `condition` (string | null, required): The grade of a B-Ware (second-hand) item as its badge writes it, e.g. "Outlet A1". Null on a new item.
- `availability` (string | null, required): The stock line, e.g. "Auf Lager" or "Vorbestellung Voraussichtlich verfügbar ab 23.12.2026".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): With country: what the cart asks to ship one unit of this product there. Without: 0 when the page says shipping is free, else null, as it gives only a starting price (ab 4,99€). Null too when the product cannot be ordered now, or when the cart already held other items.
- `ean` (string | null, optional)
- `gift` (string | null, optional): The free gift that comes with the product and its value, in the page's words, e.g. "Gratis Geschenk(e) im Wert von 29,90 € bei diesem Artikel enthalten: 1x noblechairs Memory Foam Kissen-Set". Null when the page shows none.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `promotions` (array, optional): The promotion boxes above the price, each in the page's words: a game that comes with a mainboard, the warranty of a PC, a voucher. Empty when the page shows none.
- `stock_status` (string | null, optional)
- `shipping_note` (string | null, optional): The line under the price, e.g. "Inkl. MwSt., zzgl. Versandkosten ab 4,99€". It is the same for every country: "kostenloser Versand" holds for Germany only.
- `list_price_text` (string | null, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Caseking product" do?

Read one product of caseking.de, the German PC hardware shop, from its URL or its article number (LUNA-071, as Search Caseking products returns it). Returns its id, name, url, brand, EAN, price and list_price (the struck-through price of a reduced item) in EUR, coupon (a voucher or code that lowers the price further, null when the page shows none), promotions (the promotion boxes of the page, such as a game that comes with a mainboard), gift (the free gift and its value), availability as the page writes it (Auf Lager, Vorbestellung with its date, or that it is no longer available), the shipping line, images, badges, breadcrumb, short description, rating, review_count and the reviews the page shows. country sets the delivery country, from those Caseking delivers to: the price then holds that country's VAT, and shipping_price is what the cart asks to ship the product there. Caseking takes a country only with an item in the cart, so the run puts one in, then takes it out again. ships_to names the country the price is for, Germany by default. A product that does not exist fails with cause "not_found".

### How do I automatically get Caseking product on caseking.de?

Ask an AI agent connected to Reduck to run reduck/caseking.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product

### Is there a caseking.de API to get Caseking product?

You do not need one. "Get Caseking product" drives the real caseking.de pages in a browser, so it works whether or not caseking.de offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, ean, url, gift, name, brand, price, badges, coupon, images, rating, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, promotions, availability, review_count, stock_status, shipping_note, shipping_price, list_price_text, short_description.

### Do I need to be logged in to caseking.de?

No. It only uses pages of caseking.de that are reachable without signing in.

### Does it change anything on caseking.de, or only read data?

It only reads. It looks things up on caseking.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/caseking.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/caseking.de/get-product
