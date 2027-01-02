# Get asgoodasnew.de product

Automatically get asgoodasnew.de product on asgoodasnew.de. Read one product of asgoodasnew.de, the German shop of refurbished phones, tablets, Macs and electronics, from the URL of its page (one condition of one model, as search-products gives it). Returns its name, article number, the condition the page selects, the price without the site-wide voucher and the voucher in coupon ("nur 319,- mit dem Code REMADE"), the price with the voucher, its lowest price of the last 30 days, the stock and delivery line, its pictures, its star rating and review count, and every condition and storage option the page offers with its price difference and stock. A product page of a model (without a condition) opens its default condition: url is then that page. The shop delivers in Germany only and has no place picker: ships_to is null.

- Site: asgoodasnew.de
- Address: `reduck/asgoodasnew.de/get-product`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asgoodasnew.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/get-product
```

## Input

- `url` (string, required): The URL of a product page of asgoodasnew.de, as search-products gives it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without the voucher of coupon, in euros: the "Statt" price beside a voucher price, else the price shown.
- `coupon` (string | null, required): The voucher the page offers, in its words ("nur 319,- mit dem Code REMADE"). Null when none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): The condition the page selects ("Wie neu").
- `list_price` (number | null, required): The "Statt" price when the page shows it beside a price that needs no voucher. Null otherwise.
- `availability` (string | null, required): The page's stock and delivery line ("versandfertig, in 1-2 Tagen bei dir.").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The product page shows no delivery price: null.
- `id` (string | null, optional): "Art. Nr." of the page (AN585554).
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `options` (array, optional): Each choice the page offers (storage, condition), with its group label, its label, the price difference it shows and whether it is selected or out of stock.
- `in_stock` (boolean | null, optional)
- `voucher_code` (string | null, optional)
- `condition_notes` (array, optional)
- `price_with_voucher` (number | null, optional): The price the page shows with the voucher code ("nur 319,-"). Null when the page shows no voucher.
- `lowest_price_30_days` (string | null, optional): The page's line on it, as written.

## FAQ

### What does "Get asgoodasnew.de product" do?

Read one product of asgoodasnew.de, the German shop of refurbished phones, tablets, Macs and electronics, from the URL of its page (one condition of one model, as search-products gives it). Returns its name, article number, the condition the page selects, the price without the site-wide voucher and the voucher in coupon ("nur 319,- mit dem Code REMADE"), the price with the voucher, its lowest price of the last 30 days, the stock and delivery line, its pictures, its star rating and review count, and every condition and storage option the page offers with its price difference and stock. A product page of a model (without a condition) opens its default condition: url is then that page. The shop delivers in Germany only and has no place picker: ships_to is null.

### How do I automatically get asgoodasnew.de product on asgoodasnew.de?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/get-product

### Is there a asgoodasnew.de API to get asgoodasnew.de product?

You do not need one. "Get asgoodasnew.de product" drives the real asgoodasnew.de pages in a browser, so it works whether or not asgoodasnew.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, mpn, url, name, brand, price, coupon, images, rating, options, currency, delivery, in_stock, ships_to, condition, list_price, availability, review_count, voucher_code, shipping_price, condition_notes, price_with_voucher, lowest_price_30_days.

### Do I need to be logged in to asgoodasnew.de?

No. It only uses pages of asgoodasnew.de that are reachable without signing in.

### Does it change anything on asgoodasnew.de, or only read data?

It only reads. It looks things up on asgoodasnew.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asgoodasnew.de/get-product
