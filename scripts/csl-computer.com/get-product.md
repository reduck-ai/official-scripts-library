# Get CSL-Computer product

Automatically get CSL-Computer product on csl-computer.com. Read one CSL-Computer product page from its URL: name, price as configured, struck-through UVP, delivery time, rating, components, pictures and the reviews the page shows. Prices in EUR for Germany.

- Site: csl-computer.com
- Address: `reduck/csl-computer.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csl-computer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.csl-computer.com/pc-csl-sprint-5877-ryzen-7.html

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `financing` (string | null, optional)
- `components` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (number | null, optional)
- `shipping_note` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get CSL-Computer product" do?

Read one CSL-Computer product page from its URL: name, price as configured, struck-through UVP, delivery time, rating, components, pictures and the reviews the page shows. Prices in EUR for Germany.

### How do I automatically get CSL-Computer product on csl-computer.com?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/get-product

### Is there a csl-computer.com API to get CSL-Computer product?

You do not need one. "Get CSL-Computer product" drives the real csl-computer.com pages in a browser, so it works whether or not csl-computer.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, gtin, name, price, coupon, images, rating, reviews, currency, delivery, ships_to, condition, financing, components, list_price, price_text, description, availability, review_count, shipping_note, shipping_price, list_price_label.

### Do I need to be logged in to csl-computer.com?

No. It only uses pages of csl-computer.com that are reachable without signing in.

### Does it change anything on csl-computer.com, or only read data?

It only reads. It looks things up on csl-computer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csl-computer.com/get-product
