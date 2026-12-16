# Get Power.fi product

Automatically get Power.fi product on power.fi. Read one product of the Finnish electronics shop Power.fi from its link or its product number: name, brand, category, price in euros and the earlier price of a product on offer with the site's sentence about it, pictures, the web stock line and the store pickup line, rating and review count, the home delivery line, badges, highlights, energy class, manufacturer model, GTIN, limit per customer and warranty. A link that leads to another product is refused and names it; a product that is gone is refused with cause not_found.

- Site: power.fi
- Address: `reduck/power.fi/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/power.fi/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/power.fi/get-product
```

## Input

- `url` (string, optional): The product's Power.fi link, ending in /p-<number>/, as Search Power.fi products returns it.
- `product_id` (string, optional): Power's product number, from Search Power.fi products. Used when url is not given.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in euros.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5, to one decimal as the page shows it. Null when no one rated it.
- `currency` (string | null, required): EUR. Null when the page shows no price.
- `condition` (string | null, required): Null: the page states the condition of a used RePOWER phone only in its name.
- `product_id` (string, required)
- `availability` (string | null, required): The page's web stock line, for example "Varastossa", "Toimitus myymälöistä" or "Ei varastossa".
- `review_count` (integer | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional)
- `category` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The price the page gives before the offer: the earlier price (Aiempi hinta) when there is one, else the lowest price of the 30 days before the campaign. Null when none.
- `description` (string | null, optional)
- `energy_class` (string | null, optional)
- `warranty_months` (integer | null, optional)
- `campaign_ends_at` (string | null, optional): The end of the campaign of the offer, ISO 8601, when the site gives it.
- `list_price_label` (string | null, optional): The site's sentence about the earlier price and the campaign dates, when its data gives one.
- `max_per_customer` (integer | null, optional)
- `click_and_collect` (string | null, optional): The page's store pickup line, for example "Click&Collect heti 16 myymälästä".

## FAQ

### What does "Get Power.fi product" do?

Read one product of the Finnish electronics shop Power.fi from its link or its product number: name, brand, category, price in euros and the earlier price of a product on offer with the site's sentence about it, pictures, the web stock line and the store pickup line, rating and review count, the home delivery line, badges, highlights, energy class, manufacturer model, GTIN, limit per customer and warranty. A link that leads to another product is refused and names it; a product that is gone is refused with cause not_found.

### How do I automatically get Power.fi product on power.fi?

Ask an AI agent connected to Reduck to run reduck/power.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/get-product

### Is there a power.fi API to get Power.fi product?

You do not need one. "Get Power.fi product" drives the real power.fi pages in a browser, so it works whether or not power.fi offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, gtin, name, brand, model, price, badges, images, rating, category, currency, condition, highlights, list_price, product_id, description, availability, energy_class, review_count, warranty_months, campaign_ends_at, list_price_label, max_per_customer, click_and_collect.

### Do I need to be logged in to power.fi?

No. It only uses pages of power.fi that are reachable without signing in.

### Does it change anything on power.fi, or only read data?

It only reads. It looks things up on power.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/power.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/power.fi/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/power.fi/get-product
