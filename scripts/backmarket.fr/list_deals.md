# List Back Market France deals

Automatically list Back Market France deals on backmarket.fr. List the deals of backmarket.fr's deals page (Bons plans): its sections (a flash sale, the price drops of smartphones, laptops, tablets, consoles...) and their tabs, and the products each one shows. For each product: name, product id, offer id, link, picture, the price the card shows (after the discount at payment it states, when it states one) in EUR, that discount and its code, the price before it, the price when new shown struck through, the marketing badge, the condition grade, rating, review count and stock. Without a tab, returns the products of the first tab of every section; pass a tab id from tabs to read that tab only. Sections and tabs change with Back Market's events. Pass a product link to Get Back Market France product.

- Site: backmarket.fr
- Address: `reduck/backmarket.fr/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs. Omit to read the first tab of every section.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional): The tab read, or null when the run read the first tab of every section.

## FAQ

### What does "List Back Market France deals" do?

List the deals of backmarket.fr's deals page (Bons plans): its sections (a flash sale, the price drops of smartphones, laptops, tablets, consoles...) and their tabs, and the products each one shows. For each product: name, product id, offer id, link, picture, the price the card shows (after the discount at payment it states, when it states one) in EUR, that discount and its code, the price before it, the price when new shown struck through, the marketing badge, the condition grade, rating, review count and stock. Without a tab, returns the products of the first tab of every section; pass a tab id from tabs to read that tab only. Sections and tabs change with Back Market's events. Pass a product link to Get Back Market France product.

### How do I automatically list Back Market France deals on backmarket.fr?

Ask an AI agent connected to Reduck to run reduck/backmarket.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/list_deals

### Is there a backmarket.fr API to list Back Market France deals?

You do not need one. "List Back Market France deals" drives the real backmarket.fr pages in a browser, so it works whether or not backmarket.fr offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to backmarket.fr?

No. It only uses pages of backmarket.fr that are reachable without signing in.

### Does it change anything on backmarket.fr, or only read data?

It only reads. It looks things up on backmarket.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.fr/list_deals
