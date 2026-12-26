# Get Dillard's product

Automatically get Dillard's product on dillards.com. Read one Dillard's product page from its URL or its id, for the country to ship to (the United States by default): name, brand, item number, price and the price before a reduction with its label (for example "Permanently Reduced" and "Orig."), images, rating and review count, badges (for example "Dillard's Exclusive"), sizes, colors, description, the shipping line the page shows ("SHIPS FREE - Exclusions Apply"), the country it ships to, and the first 8 reviews, newest first, with the total count. Prices are in the currency the site shows for that country. A product that does not ship abroad says so in its availability. A country Dillard's does not ship to, or a product that is gone, fails with an error.

- Site: dillards.com
- Address: `reduck/dillards.com/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dillards.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dillards.com/get-product
```

## Input

- `url` (string, required): The product's link on dillards.com (https://www.dillards.com/p/<name>/<id>), as Search Dillard's products returns it, or its id alone (the number at the end of the link).
- `country` (string, optional): The country to ship to, as a two-letter code (US, BS, CA, GB). Outside the US, prices are in the currency of that country.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `deal` (string | null, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `rating` (number | null, optional)
- `options` (object, optional)
- `reviews` (array, optional)
- `delivery` (string | null, optional)
- `features` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `price_max` (number | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `item_number` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `reviews_total` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Dillard's product" do?

Read one Dillard's product page from its URL or its id, for the country to ship to (the United States by default): name, brand, item number, price and the price before a reduction with its label (for example "Permanently Reduced" and "Orig."), images, rating and review count, badges (for example "Dillard's Exclusive"), sizes, colors, description, the shipping line the page shows ("SHIPS FREE - Exclusions Apply"), the country it ships to, and the first 8 reviews, newest first, with the total count. Prices are in the currency the site shows for that country. A product that does not ship abroad says so in its availability. A country Dillard's does not ship to, or a product that is gone, fails with an error.

### How do I automatically get Dillard's product on dillards.com?

Ask an AI agent connected to Reduck to run reduck/dillards.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/get-product

### Is there a dillards.com API to get Dillard's product?

You do not need one. "Get Dillard's product" drives the real dillards.com pages in a browser, so it works whether or not dillards.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, deal, name, brand, price, sizes, badges, colors, images, rating, options, reviews, currency, delivery, features, ships_to, condition, price_max, list_price, price_text, description, item_number, availability, review_count, reviews_total, shipping_price, list_price_label.

### Do I need to be logged in to dillards.com?

No. It only uses pages of dillards.com that are reachable without signing in.

### Does it change anything on dillards.com, or only read data?

It only reads. It looks things up on dillards.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dillards.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dillards.com/get-product
