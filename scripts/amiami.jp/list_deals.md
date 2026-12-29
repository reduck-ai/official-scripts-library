# List amiami.jp sale items

Automatically list amiami.jp sale items on amiami.jp. The products the AmiAmi online shop (amiami.jp) sells on sale now (セール品), 60 a page, with their price in yen, discount, picture and badges, and the deals places of the shop in tabs. An empty list when no product is on sale.

- Site: amiami.jp
- Address: `reduck/amiami.jp/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amiami.jp/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amiami.jp/list_deals
```

## Input

- `tab` (string, optional): The id of a place from tabs
- `page` (integer, optional)
- `sort` (string, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List amiami.jp sale items" do?

The products the AmiAmi online shop (amiami.jp) sells on sale now (セール品), 60 a page, with their price in yen, discount, picture and badges, and the deals places of the shop in tabs. An empty list when no product is on sale.

### How do I automatically list amiami.jp sale items on amiami.jp?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/list_deals

### Is there a amiami.jp API to list amiami.jp sale items?

You do not need one. "List amiami.jp sale items" drives the real amiami.jp pages in a browser, so it works whether or not amiami.jp offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to amiami.jp?

No. It only uses pages of amiami.jp that are reachable without signing in.

### Does it change anything on amiami.jp, or only read data?

It only reads. It looks things up on amiami.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amiami.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amiami.jp/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amiami.jp/list_deals
