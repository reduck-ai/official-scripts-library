# List Philips US deals

Automatically list Philips US deals on usa.philips.com. List the deals of the Philips US store (usa.philips.com), one deals page at a time. tabs gives the deals pages its promotions page links: those of its menu (Sonicare deals, Mother and Child Care deals) and its sales (for example its holiday sale), each with the dates the page writes for a sale. Without a tab it reads the first deals page of the menu. Each deal has its model number, title, product URL, picture, sale price and the price before the discount in US dollars with the label the page gives it ("Suggested retail price", "Price was"), and the discount badge (for example "-20%"); a product the page lists without a lower price has list_price null. One page of the listing (24 products) at a time: pass next_page back as page; it is null on the last page. A tab that is not on the promotions page, or a sale that has ended, is refused with the list of tabs.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example oral-healthcare-deals). Omit for the store's current deals page.
- `page` (integer, optional): Page of the listing, from next_page of the previous call.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the store's promotions page: those of its menu, then its sales.
- `deals` (array, required)
- `label` (string | null, optional)
- `next_page` (integer | null, optional): Pass it back as page; null on the last page.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Philips US deals" do?

List the deals of the Philips US store (usa.philips.com), one deals page at a time. tabs gives the deals pages its promotions page links: those of its menu (Sonicare deals, Mother and Child Care deals) and its sales (for example its holiday sale), each with the dates the page writes for a sale. Without a tab it reads the first deals page of the menu. Each deal has its model number, title, product URL, picture, sale price and the price before the discount in US dollars with the label the page gives it ("Suggested retail price", "Price was"), and the discount badge (for example "-20%"); a product the page lists without a lower price has list_price null. One page of the listing (24 products) at a time: pass next_page back as page; it is null on the last page. A tab that is not on the promotions page, or a sale that has ended, is refused with the list of tabs.

### How do I automatically list Philips US deals on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_deals

### Is there a usa.philips.com API to list Philips US deals?

You do not need one. "List Philips US deals" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, label, next_page, total_results.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It only reads. It looks things up on usa.philips.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/list_deals
