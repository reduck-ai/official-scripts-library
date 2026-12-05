# Get Dyson deals (France)

Automatically get Dyson deals (France) on dyson.fr. List the products on sale on the Dyson France deals page, with prices, savings and stock status.

- Site: dyson.fr
- Address: `reduck/dyson.fr/get-deals`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to watch Dyson discounts in the French store. For each product you get its code, name, link, price, price before discount, saving, recycling fee, badge, stock status, rating and review count. It also lists the deals categories, so you can read one category. The deals change with Dyson's campaigns. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.fr/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-deals
```

## Input

- `category` (string, optional): Slug of a deals category page, as given in categories of an earlier run, for example aspirateurs. Omit for the main deals page.

## Output

- `url` (string, required): The deals page read.
- `items` (array, required): The products of the deals page, in its order.
- `country` (string, required)
- `categories` (array, required): The deals category pages the store links to.
- `unlisted_ids` (array, required): Product codes the page shows that the store's search does not return (bundles or products no longer sold online).
- `category` (string | null, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Get Dyson deals (France)" do?

List the products of the Dyson France deals page (dyson.fr/offres-du-moment), or of one of its category pages, in the page's order, each with its product code, name, link, image, type, category, price, price before discount, saving and currency, recycling fee, badge, stock status, rating and review count. categories lists the deals category pages the store links to, with the slug to pass as category. Deals change with Dyson's campaigns; a category the store does not have fails with an error that lists the ones it does.

### How do I automatically get Dyson deals (France) on dyson.fr?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-deals

### Is there a dyson.fr API to get Dyson deals (France)?

You do not need one. "Get Dyson deals (France)" drives the real dyson.fr pages in a browser, so it works whether or not dyson.fr offers an API for this.

### What information do I need to provide?

Optional: category.

### What does it return?

It returns url, items, country, category, categories, unlisted_ids, total_results.

### Do I need to be logged in to dyson.fr?

No. It only uses pages of dyson.fr that are reachable without signing in.

### Does it change anything on dyson.fr, or only read data?

It only reads. It looks things up on dyson.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.fr/get-deals
