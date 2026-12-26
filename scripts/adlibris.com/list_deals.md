# List Adlibris deals

Automatically list Adlibris deals on adlibris.com. List the reduced products of an Adlibris Sweden campaign page (by default its current deals page, such as Winter Deals), 24 a page: each product's URL, id, name, authors or brand, deal price and regular price in SEK, badges (discount, series part), stock line, picture, rating and review count, with the total count. Returns the campaign pages the site links to in tabs: pass one's id as tab to read that page. Pass page for the next pages. A campaign with no product returns an empty list.

- Site: adlibris.com
- Address: `reduck/adlibris.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adlibris.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adlibris.com/list_deals
```

## Input

- `tab` (string, optional): A campaign page, by its id from tabs (for example deals). Omit for the site's deals page.
- `page` (integer, optional): The page of products, 24 a page, from 1.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "List Adlibris deals" do?

List the reduced products of an Adlibris Sweden campaign page (by default its current deals page, such as Winter Deals), 24 a page: each product's URL, id, name, authors or brand, deal price and regular price in SEK, badges (discount, series part), stock line, picture, rating and review count, with the total count. Returns the campaign pages the site links to in tabs: pass one's id as tab to read that page. Pass page for the next pages. A campaign with no product returns an empty list.

### How do I automatically list Adlibris deals on adlibris.com?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/list_deals

### Is there a adlibris.com API to list Adlibris deals?

You do not need one. "List Adlibris deals" drives the real adlibris.com pages in a browser, so it works whether or not adlibris.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, total_pages.

### Do I need to be logged in to adlibris.com?

No. It only uses pages of adlibris.com that are reachable without signing in.

### Does it change anything on adlibris.com, or only read data?

It only reads. It looks things up on adlibris.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adlibris.com/list_deals
