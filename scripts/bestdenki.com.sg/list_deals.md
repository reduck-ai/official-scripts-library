# List Best Denki Singapore deals

Automatically list Best Denki Singapore deals on bestdenki.com.sg. List the products of bestdenki.com.sg's (Best Denki Singapore) sale categories, one page at a time: each product's URL, SKU, name, price and price before the discount in Singapore dollars, sale label and picture. Without tab it reads the Sale category; tabs lists the other sale categories (Deals, Super Sale, Premium Deals, Home Sale) by id, to pass back as tab. A product of these categories that shows no price before the discount has list_price null. Best Denki may refuse browsers outside Singapore: run it through Singapore.

- Site: bestdenki.com.sg
- Address: `reduck/bestdenki.com.sg/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestdenki.com.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/list_deals
```

## Input

- `tab` (string, optional): A sale category by its id from tabs. Default: Sale.
- `page` (integer, optional)
- `limit` (integer, optional)

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer | null, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `has_next` (boolean, optional)

## FAQ

### What does "List Best Denki Singapore deals" do?

List the products of bestdenki.com.sg's (Best Denki Singapore) sale categories, one page at a time: each product's URL, SKU, name, price and price before the discount in Singapore dollars, sale label and picture. Without tab it reads the Sale category; tabs lists the other sale categories (Deals, Super Sale, Premium Deals, Home Sale) by id, to pass back as tab. A product of these categories that shows no price before the discount has list_price null. Best Denki may refuse browsers outside Singapore: run it through Singapore.

### How do I automatically list Best Denki Singapore deals on bestdenki.com.sg?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/list_deals

### Is there a bestdenki.com.sg API to list Best Denki Singapore deals?

You do not need one. "List Best Denki Singapore deals" drives the real bestdenki.com.sg pages in a browser, so it works whether or not bestdenki.com.sg offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, has_next.

### Do I need to be logged in to bestdenki.com.sg?

No. It only uses pages of bestdenki.com.sg that are reachable without signing in.

### Does it change anything on bestdenki.com.sg, or only read data?

It only reads. It looks things up on bestdenki.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestdenki.com.sg/list_deals
