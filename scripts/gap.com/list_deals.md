# List Gap deals

Automatically list Gap deals on gap.com. List the products on sale at the Gap US store (gap.com): the first page (up to 30 products) of a Sale section of the site menu (Women, Men, Girls, Boys, Baby, Toddler Girl, Toddler Boy), as the page lists them. Each deal has its product id and color id, link, name, color, sale price and regular price in US dollars, percent off, rating, review count, picture, and the flags and badges shown on the card (for example Final sale). Also returns the Sale sections of the menu in tabs, each with its name and id, and the section's page count: pass an id as tab to read that section. Without tab, it reads the women's Sale section. Pass a productId or url to Get Gap product to see the sizes.

- Site: gap.com
- Address: `reduck/gap.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gap.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gap.com/list_deals
```

## Input

- `tab` (string, optional): Id of a Sale section, from tabs of an earlier run. Default: the women's Sale section.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `name` (string | null, optional)
- `currency` (string, optional): The currency of the prices: USD.
- `totalPages` (integer | null, optional)

## FAQ

### What does "List Gap deals" do?

List the products on sale at the Gap US store (gap.com): the first page (up to 30 products) of a Sale section of the site menu (Women, Men, Girls, Boys, Baby, Toddler Girl, Toddler Boy), as the page lists them. Each deal has its product id and color id, link, name, color, sale price and regular price in US dollars, percent off, rating, review count, picture, and the flags and badges shown on the card (for example Final sale). Also returns the Sale sections of the menu in tabs, each with its name and id, and the section's page count: pass an id as tab to read that section. Without tab, it reads the women's Sale section. Pass a productId or url to Get Gap product to see the sizes.

### How do I automatically list Gap deals on gap.com?

Ask an AI agent connected to Reduck to run reduck/gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/list_deals

### Is there a gap.com API to list Gap deals?

You do not need one. "List Gap deals" drives the real gap.com pages in a browser, so it works whether or not gap.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, name, tabs, deals, currency, totalPages.

### Do I need to be logged in to gap.com?

No. It only uses pages of gap.com that are reachable without signing in.

### Does it change anything on gap.com, or only read data?

It only reads. It looks things up on gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gap.com/list_deals
