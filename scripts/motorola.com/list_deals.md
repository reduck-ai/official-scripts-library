# List Motorola US deals

Automatically list Motorola US deals on motorola.com. List the deals of Motorola's US store (motorola.com/us), from its deals page (the specials page, called December deals in its menu now), 30 per page: each product's name, colour, part number, URL, image, sale price and regular price in USD, the saving (amount and percent) as the site gives it, the promotion flags of its card (for example a free accessory), stock status and monthly payment offer. Returns the deals places in tabs (specials); pass one as tab. Pass page for the next page; has_next_page says when to stop. When the page holds no deal, deals is empty.

- Site: motorola.com
- Address: `reduck/motorola.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/motorola.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, by its id from tabs: specials, the store's deals page.
- `page` (integer, optional): Page of 30 deals; has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): How many products the deals page holds.
- `page_count` (integer | null, optional)
- `max_saving_percent` (number | null, optional)

## FAQ

### What does "List Motorola US deals" do?

List the deals of Motorola's US store (motorola.com/us), from its deals page (the specials page, called December deals in its menu now), 30 per page: each product's name, colour, part number, URL, image, sale price and regular price in USD, the saving (amount and percent) as the site gives it, the promotion flags of its card (for example a free accessory), stock status and monthly payment offer. Returns the deals places in tabs (specials); pass one as tab. Pass page for the next page; has_next_page says when to stop. When the page holds no deal, deals is empty.

### How do I automatically list Motorola US deals on motorola.com?

Ask an AI agent connected to Reduck to run reduck/motorola.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_deals

### Is there a motorola.com API to list Motorola US deals?

You do not need one. "List Motorola US deals" drives the real motorola.com pages in a browser, so it works whether or not motorola.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, page_count, has_next_page, max_saving_percent.

### Do I need to be logged in to motorola.com?

No. It only uses pages of motorola.com that are reachable without signing in.

### Does it change anything on motorola.com, or only read data?

It only reads. It looks things up on motorola.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/motorola.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/motorola.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/motorola.com/list_deals
