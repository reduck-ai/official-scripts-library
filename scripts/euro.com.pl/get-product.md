# Get RTV EURO AGD product

Automatically get RTV EURO AGD product on euro.com.pl. Read one product of euro.com.pl (RTV EURO AGD, Poland) from its page URL or its catalogue number (nr kat.): name, brand, model, EAN, category, price in PLN with its label, the price without the code and the code line when the price needs a code, the manufacturer's suggested price, the lowest price of the last 30 days, pictures, badges, rating and review count, the reviews the page shows, availability and the delivery lines in Polish (for example "Brak możliwości dostawy" when it cannot be delivered), whether it is in stock, its variants and promotions. A link or number of a product that no longer exists fails with an error.

- Site: euro.com.pl
- Address: `reduck/euro.com.pl/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euro.com.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/get-product
```

## Input

- `id` (string, optional): The shop's catalogue number (nr kat., the id of search-products), e.g. 1364005. Used when url is not given.
- `url` (string, optional): The product page, e.g. https://www.euro.com.pl/pralki/bosch-serie-6-wgg244z9pl-9kg-1400obr-min.bhtml (the url of search-products).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The main price of the page, in PLN. When the page shows a code, the price with that code.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, e.g. "Darmowa dostawa pojutrze".
- `condition` (string | null, required): Null: the page of a new product states no condition.
- `availability` (string | null, required): The first delivery line of the page, in Polish, e.g. "Najwcześniej u Ciebie: już pojutrze!" or "Brak możliwości dostawy".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives no delivery price as a figure.
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional)
- `gtin13` (string | null, optional)
- `reviews` (array, optional)
- `voucher` (string | null, optional): The code line of the price.
- `category` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `variants` (string | null, optional)
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional): The badge above the price, e.g. "Z KODEM -300 zł".
- `delivery_lines` (array, optional)
- `suggested_price` (number | null, optional): Sugerowana cena producenta.
- `price_without_code` (number | null, optional): Cena bez kodu.
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get RTV EURO AGD product" do?

Read one product of euro.com.pl (RTV EURO AGD, Poland) from its page URL or its catalogue number (nr kat.): name, brand, model, EAN, category, price in PLN with its label, the price without the code and the code line when the price needs a code, the manufacturer's suggested price, the lowest price of the last 30 days, pictures, badges, rating and review count, the reviews the page shows, availability and the delivery lines in Polish (for example "Brak możliwości dostawy" when it cannot be delivered), whether it is in stock, its variants and promotions. A link or number of a product that no longer exists fails with an error.

### How do I automatically get RTV EURO AGD product on euro.com.pl?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/get-product

### Is there a euro.com.pl API to get RTV EURO AGD product?

You do not need one. "Get RTV EURO AGD product" drives the real euro.com.pl pages in a browser, so it works whether or not euro.com.pl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, model, price, badges, gtin13, images, rating, reviews, voucher, category, currency, delivery, in_stock, variants, condition, price_text, promotions, description, price_label, availability, review_count, delivery_lines, shipping_price, suggested_price, price_without_code, lowest_price_30_days.

### Do I need to be logged in to euro.com.pl?

No. It only uses pages of euro.com.pl that are reachable without signing in.

### Does it change anything on euro.com.pl, or only read data?

It only reads. It looks things up on euro.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euro.com.pl/get-product
