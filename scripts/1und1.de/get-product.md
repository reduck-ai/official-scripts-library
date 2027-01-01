# Get a 1&1 device

Automatically get a 1&1 device on 1und1.de. Read one device that 1&1 (1und1.de) sells with a mobile contract, from the link of its page: its name, the monthly total the page shows first (device instalment plus tariff, in euros a month) with its parts and their struck-through prices, the price after the first months, the one-time total, the tariff, the selected colour and storage, its pictures, its availability line, and every variant with its own monthly total. 1&1 shows no rating, no delivery price and no delivery date on its device pages: those fields are null. A link that is not a device page (a tariff or a guide page) fails with an error that says so.

- Site: 1und1.de
- Address: `reduck/1und1.de/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1und1.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1und1.de/get-product
```

## Input

- `url` (string, required): The link of a device page of 1&1 (https://mobile.1und1.de/iphone-18-pro), as 1und1.de/search-products returns it, or its path (iphone-18-pro). A link can carry ?color=<COLOUR>&size=<GB> to select a variant, as variants gives it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The monthly total the page shows first (Monatliche Gesamtkosten): the device instalment plus the tariff it comes with, in euros a month. price_label and price_text give the page's words.
- `images` (array, required): The pictures of the selected colour, main one first.
- `currency` (string | null, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `coupon` (string | null, optional)
- `rating` (number | null, optional)
- `tariff` (string | null, optional)
- `storage` (string | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional): Null: the page strikes through only the price of one part of the monthly total, given in monthly_costs.
- `price_text` (string | null, optional)
- `price_after` (array, optional): The lines under the monthly total: the months it holds for, and the price afterwards (Anschließend).
- `price_label` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `monthly_costs` (array, optional): The parts of the monthly total as the price overview lists them: the device instalment and the tariff, each with its price, its struck-through price and its terms.
- `one_time_price` (number | null, optional): Einmalige Gesamtkosten: what is paid once besides the monthly total, in euros.
- `shipping_price` (number | null, optional)
- `one_time_price_text` (string | null, optional)
- `one_time_price_label` (string | null, optional)

## FAQ

### What does "Get a 1&1 device" do?

Read one device that 1&1 (1und1.de) sells with a mobile contract, from the link of its page: its name, the monthly total the page shows first (device instalment plus tariff, in euros a month) with its parts and their struck-through prices, the price after the first months, the one-time total, the tariff, the selected colour and storage, its pictures, its availability line, and every variant with its own monthly total. 1&1 shows no rating, no delivery price and no delivery date on its device pages: those fields are null. A link that is not a device page (a tariff or a guide page) fails with an error that says so.

### How do I automatically get a 1&1 device on 1und1.de?

Ask an AI agent connected to Reduck to run reduck/1und1.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/get-product

### Is there a 1und1.de API to get a 1&1 device?

You do not need one. "Get a 1&1 device" drives the real 1und1.de pages in a browser, so it works whether or not 1und1.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, color, price, coupon, images, rating, tariff, storage, category, currency, delivery, ships_to, variants, condition, list_price, price_text, price_after, price_label, availability, review_count, monthly_costs, one_time_price, shipping_price, one_time_price_text, one_time_price_label.

### Do I need to be logged in to 1und1.de?

No. It only uses pages of 1und1.de that are reachable without signing in.

### Does it change anything on 1und1.de, or only read data?

It only reads. It looks things up on 1und1.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1und1.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1und1.de/get-product
