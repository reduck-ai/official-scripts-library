# Get Smyths Toys product

Automatically get Smyths Toys product on smythstoys.com. Read one product of the German store of Smyths Toys (smythstoys.com/de) from its URL or its article number: name, brand, EAN, price in euros, the crossed-out earlier price and discount badge, the manufacturer's recommended price (UVP), badges, pictures and videos, the home delivery stock line and delivery line as the page writes them, whether delivery is free, pre-order and expected stock date, Click & Collect availability, average rating and review count, key features, description and categories. A link that Smyths sends to another product is refused, naming it. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: smythstoys.com
- Address: `reduck/smythstoys.com/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smythstoys.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/get-product
```

## Input

- `id` (string, optional): The product's article number (Ref), the id of Search Smyths Toys products. Used when url is not given.
- `url` (string, optional): The product page on smythstoys.com, ending in /p/<number>, as Search Smyths Toys products returns it.

## Output

- `id` (string, required): Smyths' article number (Ref).
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in euros.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line as the page writes it for a guest, for example "KOSTENLOSE Standard Lieferung". Null when the page shows none.
- `condition` (string | null, required): Null: Smyths sells new items and the page states no condition.
- `availability` (string | null, required): The stock line of home delivery as the page writes it, for example "Auf Lager". Null when the page shows none.
- `review_count` (integer | null, required): The count shown beside the rating. Null when nobody rated it.
- `shipping_price` (number | null, required): 0 when the page says standard delivery is free for this item; null otherwise (the page then names the shipping costs only under a condition, such as free from 20 €).
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The page's other badges as written, for example "Exklusiv".
- `videos` (array, optional)
- `features` (array, optional): The list under "Wesentliche Eigenschaften".
- `pre_order` (boolean | null, optional)
- `rrp_price` (number | null, optional): The manufacturer's recommended price the page shows as "UVP".
- `categories` (array, optional)
- `list_price` (number | null, optional): The crossed-out earlier price of Smyths, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `stock_status` (string | null, optional): The site's own code for the home delivery stock, for example INSTOCK or OUTOFSTOCK.
- `discount_label` (string | null, optional): The discount badge, for example "-20%".
- `rrp_price_text` (string | null, optional)
- `age_suitability` (any, optional)
- `list_price_text` (string | null, optional)
- `click_and_collect` (object | null, optional)
- `marketing_message` (any, optional)
- `expected_stock_date` (string | null, optional)

## FAQ

### What does "Get Smyths Toys product" do?

Read one product of the German store of Smyths Toys (smythstoys.com/de) from its URL or its article number: name, brand, EAN, price in euros, the crossed-out earlier price and discount badge, the manufacturer's recommended price (UVP), badges, pictures and videos, the home delivery stock line and delivery line as the page writes them, whether delivery is free, pre-order and expected stock date, Click & Collect availability, average rating and review count, key features, description and categories. A link that Smyths sends to another product is refused, naming it. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Smyths Toys product on smythstoys.com?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/get-product

### Is there a smythstoys.com API to get Smyths Toys product?

You do not need one. "Get Smyths Toys product" drives the real smythstoys.com pages in a browser, so it works whether or not smythstoys.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, videos, currency, delivery, features, condition, pre_order, rrp_price, categories, list_price, price_text, description, availability, review_count, stock_status, discount_label, rrp_price_text, shipping_price, age_suitability, list_price_text, click_and_collect, marketing_message, expected_stock_date.

### Do I need to be logged in to smythstoys.com?

No. It only uses pages of smythstoys.com that are reachable without signing in.

### Does it change anything on smythstoys.com, or only read data?

It only reads. It looks things up on smythstoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smythstoys.com/get-product
