# List ACE (ace.co.il) deals

Automatically list ACE (ace.co.il) deals on ace.co.il. The products ACE Israel (ace.co.il) sells on sale now, from its deals section, with their price and price before the discount, badges, savings and deal end date, and the deals sections the site offers (closets, garden, winter, top 10 and others). Pass a section's id as tab to read that section only, and page to read further pages. An empty list means the section has no deal today.

- Site: ace.co.il
- Address: `reduck/ace.co.il/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ace.co.il/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ace.co.il/list_deals
```

## Input

- `tab` (string, optional): An id from tabs, such as closets or top10. The default, sale, holds all the site's deals.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List ACE (ace.co.il) deals" do?

The products ACE Israel (ace.co.il) sells on sale now, from its deals section, with their price and price before the discount, badges, savings and deal end date, and the deals sections the site offers (closets, garden, winter, top 10 and others). Pass a section's id as tab to read that section only, and page to read further pages. An empty list means the section has no deal today.

### How do I automatically list ACE (ace.co.il) deals on ace.co.il?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/list_deals

### Is there a ace.co.il API to list ACE (ace.co.il) deals?

You do not need one. "List ACE (ace.co.il) deals" drives the real ace.co.il pages in a browser, so it works whether or not ace.co.il offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total.

### Do I need to be logged in to ace.co.il?

No. It only uses pages of ace.co.il that are reachable without signing in.

### Does it change anything on ace.co.il, or only read data?

It only reads. It looks things up on ace.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ace.co.il/list_deals
