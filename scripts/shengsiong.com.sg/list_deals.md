# List Sheng Siong promotions

Automatically list Sheng Siong promotions on shengsiong.com.sg. Lists the products on promotion at Sheng Siong online (shengsiong.com.sg), 25 per page: price, price before the discount, promotion rules such as "Buy 2 for $X", unit price and stock. The promotion types (Bundle, Buy More Save More, Discount Deal) come back as tabs.

- Site: shengsiong.com.sg
- Address: `reduck/shengsiong.com.sg/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shengsiong.com.sg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion type from `tabs`, e.g. "discount-deal". Without it, the script reads all the promotions.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page of 25 products.

## Output

- `tab` (string | null, optional): Null when the script read all the promotions.
- `url` (string, optional)
- `page` (integer, optional)
- `tabs` (array, optional): The promotion types of the /promotions page, with their product counts.
- `deals` (array, optional): The products of this page, in the order of the site.
- `total` (integer, optional): The number of products of the tab, all pages.
- `page_count` (integer, optional)
- `next_cursor` (string | null, optional)

## FAQ

### What does "List Sheng Siong promotions" do?

Lists the products on promotion at Sheng Siong online (shengsiong.com.sg), 25 per page: price, price before the discount, promotion rules such as "Buy 2 for $X", unit price and stock. The promotion types (Bundle, Buy More Save More, Discount Deal) come back as tabs.

### How do I automatically list Sheng Siong promotions on shengsiong.com.sg?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/list_deals

### Is there a shengsiong.com.sg API to list Sheng Siong promotions?

You do not need one. "List Sheng Siong promotions" drives the real shengsiong.com.sg pages in a browser, so it works whether or not shengsiong.com.sg offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, total, page_count, next_cursor.

### Do I need to be logged in to shengsiong.com.sg?

No. It only uses pages of shengsiong.com.sg that are reachable without signing in.

### Does it change anything on shengsiong.com.sg, or only read data?

It only reads. It looks things up on shengsiong.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shengsiong.com.sg/list_deals
