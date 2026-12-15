# List Nordstrom deals

Automatically list Nordstrom deals on nordstrom.com. List the reduced products of Nordstrom.com's Sale & Clearance pages (US store), one page of about 72 at a time: each deal's id and URL (which Get Nordstrom product takes), brand and title, sale price (the low end of a range across colours and sizes) and its high end, the previous price, the largest percent off, pictures, rating, review count, shipping and pickup lines and badge codes (NEW_MARKDOWN, LIMITED_TIME_SAVINGS…). Without a tab it reads the main Sale page; tabs lists the sale sections the page offers (Women, Men, Beauty, Savings Event, New Markdowns…), whose id goes back as tab. Sort as the site offers (PercentOff, PriceLowToHigh…). Prices are in US dollars; has_next_page says when to stop.

- Site: nordstrom.com
- Address: `reduck/nordstrom.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nordstrom.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/list_deals
```

## Input

- `tab` (string, optional): A sale section by its id from tabs, for example sale/women. Omit for the main Sale page.
- `page` (integer, optional): Result page, about 72 deals each.
- `sort` (string, optional): Sort order. Default: the site's own (Featured).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `title` (string | null, optional)
- `page_count` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Nordstrom deals" do?

List the reduced products of Nordstrom.com's Sale & Clearance pages (US store), one page of about 72 at a time: each deal's id and URL (which Get Nordstrom product takes), brand and title, sale price (the low end of a range across colours and sizes) and its high end, the previous price, the largest percent off, pictures, rating, review count, shipping and pickup lines and badge codes (NEW_MARKDOWN, LIMITED_TIME_SAVINGS…). Without a tab it reads the main Sale page; tabs lists the sale sections the page offers (Women, Men, Beauty, Savings Event, New Markdowns…), whose id goes back as tab. Sort as the site offers (PercentOff, PriceLowToHigh…). Prices are in US dollars; has_next_page says when to stop.

### How do I automatically list Nordstrom deals on nordstrom.com?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/list_deals

### Is there a nordstrom.com API to list Nordstrom deals?

You do not need one. "List Nordstrom deals" drives the real nordstrom.com pages in a browser, so it works whether or not nordstrom.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, title, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to nordstrom.com?

No. It only uses pages of nordstrom.com that are reachable without signing in.

### Does it change anything on nordstrom.com, or only read data?

It only reads. It looks things up on nordstrom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nordstrom.com/list_deals
