# List ASUS US store deals

Automatically list ASUS US store deals on asus.com. List the products on the deals pages of the ASUS US store (asus.com/us/deals): each product's id, title, URL, image, ASUS Store price and regular price (with the text the page shows), the saving, the deal label, badges, category, series, size, rating, review count and buy status. Without a tab it reads the Top Deals page, which shows a few products per category; pass a tab id from tabs (laptops, displays-desktops, accessories…) to read one category, 20 products per page, with page for the next ones. Returns the deals tabs the store shows now. A product the store shows without a reduced price has list_price null.

- Site: asus.com
- Address: `reduck/asus.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab, by its id from tabs (for example laptops, displays-desktops, accessories). Omit for the Top Deals page.
- `page` (integer, optional): Page of a category tab, 20 products each; next_page of the previous call. The Top Deals page has one page.

## Output

- `tab` (string, required): The tab read (all-deals for Top Deals).
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `page` (integer, optional)
- `next_page` (integer | null, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "List ASUS US store deals" do?

List the products on the deals pages of the ASUS US store (asus.com/us/deals): each product's id, title, URL, image, ASUS Store price and regular price (with the text the page shows), the saving, the deal label, badges, category, series, size, rating, review count and buy status. Without a tab it reads the Top Deals page, which shows a few products per category; pass a tab id from tabs (laptops, displays-desktops, accessories…) to read one category, 20 products per page, with page for the next ones. Returns the deals tabs the store shows now. A product the store shows without a reduced price has list_price null.

### How do I automatically list ASUS US store deals on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals

### Is there a asus.com API to list ASUS US store deals?

You do not need one. "List ASUS US store deals" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, next_page, total_count.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/list_deals
