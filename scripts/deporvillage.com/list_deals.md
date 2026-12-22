# List deporvillage.com deals

Automatically list deporvillage.com deals on deporvillage.com. Lists the reduced products of the deporvillage.com (Spain) outlet, or of the outlet of one sport, one page at a time: name, brand, price and recommended price in EUR, pictures, sizes and stock, and the URL that Get deporvillage.com product takes. Returns the sport outlets the page links to in tabs; pass one's id as tab to read it. An outlet with no reduced product on a page returns an empty list.

- Site: deporvillage.com
- Address: `reduck/deporvillage.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/list_deals
```

## Input

- `tab` (string, optional): The id of an outlet from `tabs`, e.g. "running-outlet". Without it, the script reads the whole outlet.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page.

## Output

- `tab` (string | null, optional): Null when the script read the whole outlet.
- `url` (string, optional)
- `name` (string, optional): The name of the outlet page.
- `page` (integer, optional)
- `tabs` (array, optional): The sections the outlet page links to. Without a tab, these are the outlets of each sport.
- `deals` (array, optional): The products of this page that sell below their recommended price, in the order of the site.
- `total` (integer, optional): The number of products of the outlet page, all pages.
- `next_cursor` (string | null, optional): Null on the last page.

## FAQ

### What does "List deporvillage.com deals" do?

Lists the reduced products of the deporvillage.com (Spain) outlet, or of the outlet of one sport, one page at a time: name, brand, price and recommended price in EUR, pictures, sizes and stock, and the URL that Get deporvillage.com product takes. Returns the sport outlets the page links to in tabs; pass one's id as tab to read it. An outlet with no reduced product on a page returns an empty list.

### How do I automatically list deporvillage.com deals on deporvillage.com?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/list_deals

### Is there a deporvillage.com API to list deporvillage.com deals?

You do not need one. "List deporvillage.com deals" drives the real deporvillage.com pages in a browser, so it works whether or not deporvillage.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, name, page, tabs, deals, total, next_cursor.

### Do I need to be logged in to deporvillage.com?

No. It only uses pages of deporvillage.com that are reachable without signing in.

### Does it change anything on deporvillage.com, or only read data?

It only reads. It looks things up on deporvillage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.com/list_deals
