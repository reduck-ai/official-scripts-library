# List JD Sports Italia deals

Automatically list JD Sports Italia deals on jdsports.it. List the products JD Sports Italia (jdsports.it) sells below their earlier price, from its sale pages: each product with its JD Sports product id, name, brand, link, image, price and earlier price in euros, discount and badge, one page of up to 72 at a time. Also gives the deals pages of the site's offers menu (by category, size, brand and multi-buy campaigns) in tabs: pass the id of one as tab to read that page only; without it, the main sale page. When there is no sale, deals is empty.

- Site: jdsports.it
- Address: `reduck/jdsports.it/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jdsports.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jdsports.it/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier run, such as /uomo/scarpe-uomo/saldi/. Omit it for the main sale page.
- `page` (integer, optional): The page of products, from 1. The site shows up to 72 products on a page.

## Output

- `tab` (string, required): The id of the deals page read.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `total` (integer | null, optional)
- `currency` (string | null, optional)
- `pageCount` (integer | null, optional)

## FAQ

### What does "List JD Sports Italia deals" do?

List the products JD Sports Italia (jdsports.it) sells below their earlier price, from its sale pages: each product with its JD Sports product id, name, brand, link, image, price and earlier price in euros, discount and badge, one page of up to 72 at a time. Also gives the deals pages of the site's offers menu (by category, size, brand and multi-buy campaigns) in tabs: pass the id of one as tab to read that page only; without it, the main sale page. When there is no sale, deals is empty.

### How do I automatically list JD Sports Italia deals on jdsports.it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/list_deals

### Is there a jdsports.it API to list JD Sports Italia deals?

You do not need one. "List JD Sports Italia deals" drives the real jdsports.it pages in a browser, so it works whether or not jdsports.it offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, pageCount.

### Do I need to be logged in to jdsports.it?

No. It only uses pages of jdsports.it that are reachable without signing in.

### Does it change anything on jdsports.it, or only read data?

It only reads. It looks things up on jdsports.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jdsports.it/list_deals
