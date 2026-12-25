# List ALDI US deals

Automatically list ALDI US deals on aldi.us. List the products on sale at the ALDI US online store (aldi.us), from its Sales page, 40 a page, at the delivery area and store the site gives this browser. Returns the page's sections in tabs (On Sale Now, then by aisle, each with an id to pass back as tab), and for each deal its item id, product id, link, name, brand, size, price in US dollars, regular price, the discount label ("20% off"), the stock line and image. Without tab, it reads On Sale Now. An unknown tab fails with an error that lists the sections.

- Site: aldi.us
- Address: `reduck/aldi.us/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aldi.us/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aldi.us/list_deals
```

## Input

- `tab` (string, optional): A section of the Sales page, by its id from tabs. Omit for On Sale Now.
- `page` (integer, optional): Page of 40 deals. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `postal_code` (string | null, optional)

## FAQ

### What does "List ALDI US deals" do?

List the products on sale at the ALDI US online store (aldi.us), from its Sales page, 40 a page, at the delivery area and store the site gives this browser. Returns the page's sections in tabs (On Sale Now, then by aisle, each with an id to pass back as tab), and for each deal its item id, product id, link, name, brand, size, price in US dollars, regular price, the discount label ("20% off"), the stock line and image. Without tab, it reads On Sale Now. An unknown tab fails with an error that lists the sections.

### How do I automatically list ALDI US deals on aldi.us?

Ask an AI agent connected to Reduck to run reduck/aldi.us/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/list_deals

### Is there a aldi.us API to list ALDI US deals?

You do not need one. "List ALDI US deals" drives the real aldi.us pages in a browser, so it works whether or not aldi.us offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, postal_code, has_next_page, total_results.

### Do I need to be logged in to aldi.us?

No. It only uses pages of aldi.us that are reachable without signing in.

### Does it change anything on aldi.us, or only read data?

It only reads. It looks things up on aldi.us and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aldi.us/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aldi.us/list_deals
