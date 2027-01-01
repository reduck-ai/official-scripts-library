# List Boscov's deals

Automatically list Boscov's deals on boscovs.com. The products boscovs.com sells below their "Ticketed" price on one of its deals pages: by default its Web Deals page, or a clearance page given as tab. Returns deals (id, link, name, brand, price, Ticketed price, badge, rating, picture), one page at a time (about 30 a page), and tabs: the deals and clearance pages the site's menu links to, each with its name and id to pass back as tab. Prices are in US dollars. An empty deals list means that page shows no reduced product today.

- Site: boscovs.com
- Address: `reduck/boscovs.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boscovs.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boscovs.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs. Default: webdeals, the Web Deals page.
- `page` (integer, optional): Page of the deals page, from 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_count` (integer | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Boscov's deals" do?

The products boscovs.com sells below their "Ticketed" price on one of its deals pages: by default its Web Deals page, or a clearance page given as tab. Returns deals (id, link, name, brand, price, Ticketed price, badge, rating, picture), one page at a time (about 30 a page), and tabs: the deals and clearance pages the site's menu links to, each with its name and id to pass back as tab. Prices are in US dollars. An empty deals list means that page shows no reduced product today.

### How do I automatically list Boscov's deals on boscovs.com?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/list_deals

### Is there a boscovs.com API to list Boscov's deals?

You do not need one. "List Boscov's deals" drives the real boscovs.com pages in a browser, so it works whether or not boscovs.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_count, total_pages.

### Do I need to be logged in to boscovs.com?

No. It only uses pages of boscovs.com that are reachable without signing in.

### Does it change anything on boscovs.com, or only read data?

It only reads. It looks things up on boscovs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boscovs.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boscovs.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boscovs.com/list_deals
