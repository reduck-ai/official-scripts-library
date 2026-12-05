# Get Dyson deals (Germany)

Automatically get Dyson deals (Germany) on dyson.de. List the products on sale on the Dyson Germany deals page, with prices, savings and stock status.

- Site: dyson.de
- Address: `reduck/dyson.de/get-deals`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Use it to watch Dyson discounts in the German store. For each product you get its code, name, link, price, price before discount, saving, badge, stock status, rating and review count. It also lists the deals categories, so you can read one category. Sometimes the main deals page shows only categories and no product. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.de/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-deals
```

## Input

- `category` (string, optional): Slug of a deals category page, as given in categories of an earlier run, for example staubsauger. Omit for the main deals page.

## Output

- `url` (string, required): The deals page read.
- `items` (array, required): The products of the deals page, in its order.
- `country` (string, required)
- `categories` (array, required): The deals category pages the store links to.
- `unlisted_ids` (array, required): Product codes the page shows that the store's search does not return (bundles or products no longer sold online).
- `category` (string | null, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Get Dyson deals (Germany)" do?

List the products of the Dyson Germany deals page (dyson.de/angebote), or of one of its category pages, in the page's order, each with its product code, name, link, image, type, category, price, price before discount, saving and currency, badge, stock status, rating and review count. categories lists the deals category pages the store links to (for example staubsauger or haarpflege), with the slug to pass as category. The main deals page can send on to the current campaign's page, or list only the categories and no product: url gives the page read. Deals change with Dyson's campaigns; a category the store does not have fails with an error that lists the ones it does.

### How do I automatically get Dyson deals (Germany) on dyson.de?

Ask an AI agent connected to Reduck to run reduck/dyson.de/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-deals

### Is there a dyson.de API to get Dyson deals (Germany)?

You do not need one. "Get Dyson deals (Germany)" drives the real dyson.de pages in a browser, so it works whether or not dyson.de offers an API for this.

### What information do I need to provide?

Optional: category.

### What does it return?

It returns url, items, country, category, categories, unlisted_ids, total_results.

### Do I need to be logged in to dyson.de?

No. It only uses pages of dyson.de that are reachable without signing in.

### Does it change anything on dyson.de, or only read data?

It only reads. It looks things up on dyson.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.de/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.de/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.de/get-deals
