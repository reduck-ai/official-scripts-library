# List outdoorshop.de deals

Automatically list outdoorshop.de deals on outdoorshop.de. Lists the reduced products of the Sale page of the Adventure Company outdoor shop (www.outdoorshop.de, Germany), 60 per page: id, link, brand, name, picture, price and the manufacturer's recommended price (UVP) that the card strikes out in EUR, and the discount badge (for example "Spare 12%"). Without tab it reads the whole Sale page; tabs gives its categories (Bekleidung, Schuhe, Zelt...) with their product count, by id. Sort by newest, title or price. Pass next_cursor back as cursor for the next page.

- Site: outdoorshop.de
- Address: `reduck/outdoorshop.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/outdoorshop.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/list_deals
```

## Input

- `tab` (string, optional): A category of the Sale page by its id from tabs, for example schuhe. Omit for the whole Sale page.
- `sort` (string, optional): The order of the page: newest first (the shop's default), title or price. The shop keeps the last order of a browser, so give it on each call.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first page.

## Output

- `tab` (string, required): sale, or the id of the category read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `title` (string | null, optional)
- `page_count` (integer, optional)

## FAQ

### What does "List outdoorshop.de deals" do?

Lists the reduced products of the Sale page of the Adventure Company outdoor shop (www.outdoorshop.de, Germany), 60 per page: id, link, brand, name, picture, price and the manufacturer's recommended price (UVP) that the card strikes out in EUR, and the discount badge (for example "Spare 12%"). Without tab it reads the whole Sale page; tabs gives its categories (Bekleidung, Schuhe, Zelt...) with their product count, by id. Sort by newest, title or price. Pass next_cursor back as cursor for the next page.

### How do I automatically list outdoorshop.de deals on outdoorshop.de?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/list_deals

### Is there a outdoorshop.de API to list outdoorshop.de deals?

You do not need one. "List outdoorshop.de deals" drives the real outdoorshop.de pages in a browser, so it works whether or not outdoorshop.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, page_count, next_cursor.

### Do I need to be logged in to outdoorshop.de?

No. It only uses pages of outdoorshop.de that are reachable without signing in.

### Does it change anything on outdoorshop.de, or only read data?

It only reads. It looks things up on outdoorshop.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/outdoorshop.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/outdoorshop.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/outdoorshop.de/list_deals
