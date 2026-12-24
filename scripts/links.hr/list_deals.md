# List links.hr deals

Automatically list links.hr deals on links.hr. List the products on sale at the Links (links.hr) Croatian electronics shop, one page at a time: by default its "Sve akcije" page (all promotions), or another deals place by its id from tabs: the peripherals promotion and the outlet's display items, used items and open-box items. Each deal gives its name, URL, Links code, price and price before the discount in euros, the earlier reference price with its label, the discount badge, stickers, pictures and like count. A product the page lists without a price before the discount has list_price null. Takes a sort order and a page; has_next_page says whether a next page exists.

- Site: links.hr
- Address: `reduck/links.hr/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/links.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/links.hr/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs (for example rabljeni-proizvodi). Omit for Sve akcije (links-akcija).
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: position (the shop's default), name_asc, name_desc, price_asc, price_desc, newest.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)

## FAQ

### What does "List links.hr deals" do?

List the products on sale at the Links (links.hr) Croatian electronics shop, one page at a time: by default its "Sve akcije" page (all promotions), or another deals place by its id from tabs: the peripherals promotion and the outlet's display items, used items and open-box items. Each deal gives its name, URL, Links code, price and price before the discount in euros, the earlier reference price with its label, the discount badge, stickers, pictures and like count. A product the page lists without a price before the discount has list_price null. Takes a sort order and a page; has_next_page says whether a next page exists.

### How do I automatically list links.hr deals on links.hr?

Ask an AI agent connected to Reduck to run reduck/links.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/list_deals

### Is there a links.hr API to list links.hr deals?

You do not need one. "List links.hr deals" drives the real links.hr pages in a browser, so it works whether or not links.hr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page.

### Do I need to be logged in to links.hr?

No. It only uses pages of links.hr that are reachable without signing in.

### Does it change anything on links.hr, or only read data?

It only reads. It looks things up on links.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/links.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/links.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/links.hr/list_deals
