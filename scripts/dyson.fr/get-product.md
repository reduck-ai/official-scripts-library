# Get Dyson product (France)

Automatically get Dyson product (France) on dyson.fr. Get the full details of one product of the Dyson France store, from its product code or link.

- Site: dyson.fr
- Address: `reduck/dyson.fr/get-product`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Use it to check a product's price, discount and stock in the French store. You get the name, type, category, prices, saving, recycling fee, stock status, ratings, description, what comes in the box, warranty, instalment offer and repairability index. A code that the store does not sell fails with a clear error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-product
```

## Input

- `product` (string, required): Dyson product code, for example 494724-01 (id of Search Dyson products), or a product link of this store, for example https://www.dyson.fr/aspirateurs/lavants/v15s-detect-submarine/jaune-nickel.

## Output

- `id` (string, required): Dyson product code, for example 494724-01.
- `name` (string, required)
- `country` (string, required)
- `new` (boolean, optional)
- `url` (string | null, optional)
- `type` (string | null, optional): FINISHED_GOODS for a machine, ACCESSORIES or SPARE_PARTS.
- `badge` (string | null, optional): The label on the product, for example Cyber Week.
- `price` (number | null, optional): Price to pay, in currency.
- `family` (string | null, optional): The product line, for example V15 Detect.
- `rating` (number | null, optional): Average rating out of 5.
- `eco_tax` (number | null, optional): The recycling fee included in the price, where the store shows one.
- `savings` (number | null, optional): Amount saved, as the store shows it.
- `summary` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional): ISO 4217 code, for example USD or EUR.
- `included` (string | null, optional): What comes with it, as the store writes it.
- `warranty` (string | null, optional)
- `image_url` (string | null, optional): The product's main image.
- `promotion` (string | null, optional)
- `review_id` (string | null, optional): The product's id in the review service.
- `highlights` (array, optional)
- `list_price` (number | null, optional): Price before the discount; null when there is none.
- `description` (string | null, optional): The product's description as text.
- `instalments` (string | null, optional): The instalment offer the store shows.
- `review_count` (integer | null, optional): Number of reviews; Get Dyson product reviews reads them.
- `stock_status` (string | null, optional): For example inStock or outOfStock.
- `sub_category` (string | null, optional)
- `rating_breakdown` (array, optional)
- `recommended_percent` (number | null, optional): Share of reviewers who recommend the product, in percent.
- `repairability_index` (object | null, optional): The French repairability index; null elsewhere.

## FAQ

### What does "Get Dyson product (France)" do?

Read one product of the Dyson France store (dyson.fr) from its product code (for example 494724-01, as id of Search Dyson products) or its dyson.fr link: name, link, image, type (machine, accessory, spare part), category and product line, price, price before discount, saving and currency, recycling fee, badge and promotion, stock status, rating, review count and rating breakdown, share of reviewers who recommend it, summary, highlights, description, what comes with it, warranty, instalment offer and repairability index. A code the store does not sell, and a link of another Dyson store, fail with an error that says so.

### How do I automatically get Dyson product (France) on dyson.fr?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-product

### Is there a dyson.fr API to get Dyson product (France)?

You do not need one. "Get Dyson product (France)" drives the real dyson.fr pages in a browser, so it works whether or not dyson.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, new, url, name, type, badge, price, family, rating, country, eco_tax, savings, summary, category, currency, included, warranty, image_url, promotion, review_id, highlights, list_price, description, instalments, review_count, stock_status, sub_category, rating_breakdown, recommended_percent, repairability_index.

### Do I need to be logged in to dyson.fr?

No. It only uses pages of dyson.fr that are reachable without signing in.

### Does it change anything on dyson.fr, or only read data?

It only reads. It looks things up on dyson.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.fr/get-product
