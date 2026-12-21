# List Clas Ohlson deals

Automatically list Clas Ohlson deals on clasohlson.com. List the reduced products of the Swedish Clas Ohlson store (clasohlson.com/se), from its Outlet campaign page by default, one page of 18 at a time, in one of the site's sort orders. Each deal gives its article number, name, URL, price in SEK and the struck-through price before the discount, the discount badge (for example -73%), its labels, picture, whether it is in stock online, its star rating and review count. Returns the campaign pages the site links to in tabs: pass one id back as tab to read that page. When a campaign holds no product, deals is empty.

- Site: clasohlson.com
- Address: `reduck/clasohlson.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clasohlson.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/list_deals
```

## Input

- `tab` (string, optional): A campaign page, by its id from tabs. Default: co-outlet, the store's Outlet.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: popular (the default), rating, newest, price_desc, price_asc.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Clas Ohlson deals" do?

List the reduced products of the Swedish Clas Ohlson store (clasohlson.com/se), from its Outlet campaign page by default, one page of 18 at a time, in one of the site's sort orders. Each deal gives its article number, name, URL, price in SEK and the struck-through price before the discount, the discount badge (for example -73%), its labels, picture, whether it is in stock online, its star rating and review count. Returns the campaign pages the site links to in tabs: pass one id back as tab to read that page. When a campaign holds no product, deals is empty.

### How do I automatically list Clas Ohlson deals on clasohlson.com?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/list_deals

### Is there a clasohlson.com API to list Clas Ohlson deals?

You do not need one. "List Clas Ohlson deals" drives the real clasohlson.com pages in a browser, so it works whether or not clasohlson.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to clasohlson.com?

No. It only uses pages of clasohlson.com that are reachable without signing in.

### Does it change anything on clasohlson.com, or only read data?

It only reads. It looks things up on clasohlson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clasohlson.com/list_deals
