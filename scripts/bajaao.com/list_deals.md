# List Bajaao deals

Automatically list Bajaao deals on bajaao.com. List the reduced products of one of Bajaao's deals pages (bajaao.com). Without tab it reads Sale, the first page of the site's Deals menu, which shows all its deals at once by category (complete is true). tabs lists every deals page of that menu (for example Sale, Lightning Deals, Open Box Gear) with the id to pass back as tab. Those other pages load more products as they scroll: page gives the next 24, has_next_page says when to stop, and total_results is the count the page gives. The first page of Lightning Deals also has its featured deals. Each deal gives the product handle, URL, name, brand, deal price and price before the discount in INR with their text, the saving line and the stock line when shown, discount badges (for example "45% OFF", "Save 43%"), picture, rating and review count. A tab not in the Deals menu is refused. Sale pages change with each sales event.

- Site: bajaao.com
- Address: `reduck/bajaao.com/list_deals`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bajaao.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bajaao.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example lightning-deals-bajaao or open-box-gear). Omit for the first page of the Deals menu (Sale).
- `page` (integer, optional): Page of 24 products of a deals page that loads more as it scrolls. has_next_page says when to stop. The Sale page has one page only.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `complete` (boolean | null, required): True when the answer holds all the deals of the page (the Sale page). False when the page loads more as it scrolls: ask for the next page.
- `currency` (string, required)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional): The number of products the deals page counts. Null on the Sale page, which gives no count.

## FAQ

### What does "List Bajaao deals" do?

List the reduced products of one of Bajaao's deals pages (bajaao.com). Without tab it reads Sale, the first page of the site's Deals menu, which shows all its deals at once by category (complete is true). tabs lists every deals page of that menu (for example Sale, Lightning Deals, Open Box Gear) with the id to pass back as tab. Those other pages load more products as they scroll: page gives the next 24, has_next_page says when to stop, and total_results is the count the page gives. The first page of Lightning Deals also has its featured deals. Each deal gives the product handle, URL, name, brand, deal price and price before the discount in INR with their text, the saving line and the stock line when shown, discount badges (for example "45% OFF", "Save 43%"), picture, rating and review count. A tab not in the Deals menu is refused. Sale pages change with each sales event.

### How do I automatically list Bajaao deals on bajaao.com?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/list_deals

### Is there a bajaao.com API to list Bajaao deals?

You do not need one. "List Bajaao deals" drives the real bajaao.com pages in a browser, so it works whether or not bajaao.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, complete, currency, has_next_page, total_results.

### Do I need to be logged in to bajaao.com?

No. It only uses pages of bajaao.com that are reachable without signing in.

### Does it change anything on bajaao.com, or only read data?

It only reads. It looks things up on bajaao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bajaao.com/list_deals
