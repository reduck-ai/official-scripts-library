# List 1stDibs sale items

Automatically list 1stDibs sale items on 1stdibs.com. List the items on sale on 1stDibs, from the Sale page that its menu links to (for example the End of Year Sale), one page of about 60 at a time: each item's id, URL, name, sale price in US dollars, the sale label and discount as the tile writes them ("Sale Price | 20% Off"), its picture, Free Shipping when shown, and whether it is sponsored. Returns the sale's sections in tabs (Furniture, Jewelry, Art, Fashion…): pass one tab's id as tab to read that section only. The tiles show no price before the discount, so list_price is null. An empty deals list means the sale page shows no item.

- Site: 1stdibs.com
- Address: `reduck/1stdibs.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1stdibs.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs. Omit for the whole sale.
- `page` (integer, optional): Results page, from 1.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List 1stDibs sale items" do?

List the items on sale on 1stDibs, from the Sale page that its menu links to (for example the End of Year Sale), one page of about 60 at a time: each item's id, URL, name, sale price in US dollars, the sale label and discount as the tile writes them ("Sale Price | 20% Off"), its picture, Free Shipping when shown, and whether it is sponsored. Returns the sale's sections in tabs (Furniture, Jewelry, Art, Fashion…): pass one tab's id as tab to read that section only. The tiles show no price before the discount, so list_price is null. An empty deals list means the sale page shows no item.

### How do I automatically list 1stDibs sale items on 1stdibs.com?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/list_deals

### Is there a 1stdibs.com API to list 1stDibs sale items?

You do not need one. "List 1stDibs sale items" drives the real 1stdibs.com pages in a browser, so it works whether or not 1stdibs.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, total_results.

### Do I need to be logged in to 1stdibs.com?

No. It only uses pages of 1stdibs.com that are reachable without signing in.

### Does it change anything on 1stdibs.com, or only read data?

It only reads. It looks things up on 1stdibs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1stdibs.com/list_deals
