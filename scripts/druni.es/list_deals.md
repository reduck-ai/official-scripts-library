# List Druni deals

Automatically list Druni deals on druni.es. List the reduced products of druni.es's deals page, Ofertas Flash (new products every 24 hours), one page of 24 at a time: each deal's id, name, brand, description line, url, image, deal price and price before the discount, discount label (for example "-43 %"), badges (for example "SOLO HOY") and review count. Returns the deals places of the site in tabs; pass a tab's id as tab to read that place, and next_page as page for the next page (null on the last). An empty deals list means the page shows no deal today.

- Site: druni.es
- Address: `reduck/druni.es/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/druni.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/druni.es/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs. Default: Ofertas Flash.
- `page` (integer, optional): Page of the list; next_page gives the next one.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)

## FAQ

### What does "List Druni deals" do?

List the reduced products of druni.es's deals page, Ofertas Flash (new products every 24 hours), one page of 24 at a time: each deal's id, name, brand, description line, url, image, deal price and price before the discount, discount label (for example "-43 %"), badges (for example "SOLO HOY") and review count. Returns the deals places of the site in tabs; pass a tab's id as tab to read that place, and next_page as page for the next page (null on the last). An empty deals list means the page shows no deal today.

### How do I automatically list Druni deals on druni.es?

Ask an AI agent connected to Reduck to run reduck/druni.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/list_deals

### Is there a druni.es API to list Druni deals?

You do not need one. "List Druni deals" drives the real druni.es pages in a browser, so it works whether or not druni.es offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, next_page.

### Do I need to be logged in to druni.es?

No. It only uses pages of druni.es that are reachable without signing in.

### Does it change anything on druni.es, or only read data?

It only reads. It looks things up on druni.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/druni.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/druni.es/list_deals
