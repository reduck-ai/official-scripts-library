# Get Boots product

Automatically get Boots product on boots.com. Read one Boots (boots.com, UK) product page from its URL, as Search Boots products returns it: its name, item code, price in GBP, the struck-through price and its label ("Was" or "Worth"), the saving, size and unit price, the promotions the page lists, whether it is in stock, its standard delivery line, its picture, its average rating and review count, and the newest reviews the page shows (up to 8, with rating, title, text, date, author and whether the reviewer recommends it). Fails with a clear error when the page is not a product. Boots refuses many browsers outside the UK: run it on a cloud browser with a UK address.

- Site: boots.com
- Address: `reduck/boots.com/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product
```

## Input

- `url` (string, required): The product page on boots.com, as Search Boots products returns it, e.g. https://www.boots.com/boots-anti-dandruff-ketoconazole-2-percent-w-w-shampoo-10311191.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, rounded as the page shows it. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The standard delivery line, with its price and its condition ("Standard Delivery: £3.95 or free when you spend £25 or more.").
- `condition` (string | null, required): Null: Boots sells new products and states no condition.
- `availability` (string | null, required): The standard delivery line of the page's delivery options. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Boots' delivery price depends on the basket total.
- `id` (string, optional): The code the page shows beside the price.
- `saving` (string | null, optional): The saving line, as the page writes it ("Save £1.70").
- `reviews` (array, optional)
- `in_stock` (boolean, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `promotions` (array, optional)
- `unit_price` (string | null, optional): As the page writes it ("100 ML | £68.00 per 1L").
- `list_price_label` (string | null, optional): "Was" or "Worth", as the page writes it.

## FAQ

### What does "Get Boots product" do?

Read one Boots (boots.com, UK) product page from its URL, as Search Boots products returns it: its name, item code, price in GBP, the struck-through price and its label ("Was" or "Worth"), the saving, size and unit price, the promotions the page lists, whether it is in stock, its standard delivery line, its picture, its average rating and review count, and the newest reviews the page shows (up to 8, with rating, title, text, date, author and whether the reviewer recommends it). Fails with a clear error when the page is not a product. Boots refuses many browsers outside the UK: run it on a cloud browser with a UK address.

### How do I automatically get Boots product on boots.com?

Ask an AI agent connected to Reduck to run reduck/boots.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product

### Is there a boots.com API to get Boots product?

You do not need one. "Get Boots product" drives the real boots.com pages in a browser, so it works whether or not boots.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, rating, saving, reviews, currency, delivery, in_stock, condition, list_price, price_text, promotions, unit_price, availability, review_count, shipping_price, list_price_label.

### Do I need to be logged in to boots.com?

No. It only uses pages of boots.com that are reachable without signing in.

### Does it change anything on boots.com, or only read data?

It only reads. It looks things up on boots.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.com/get-product
