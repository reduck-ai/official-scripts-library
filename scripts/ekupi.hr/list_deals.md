# List eKupi.hr deals

Automatically list eKupi.hr deals on ekupi.hr. List the reduced products of eKupi.hr, the Croatian online shop, from its outlet ("Kupkov Outlet"): one page of 25 products with their id, name, URL, price and the struck-through price before the discount in euros, picture, rating, delivery line and badges. Without tab it reads the whole outlet; tabs lists the outlet's sections (its categories and the damaged or unpacked goods categories) with the id to pass back as tab. Sort and paging as the site offers them. When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ekupi.hr
- Address: `reduck/ekupi.hr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ekupi.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/list_deals
```

## Input

- `tab` (string, optional): A section of the outlet, by its id from tabs (for example OUT02 for large appliances, 30002 for damaged electronics). Default OUT01, the whole outlet.
- `page` (integer, optional): Result page, 25 products a page.
- `sort` (string, optional): Sort order as eKupi offers it.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `tab_name` (string | null, optional): The section's heading as the page writes it.

## FAQ

### What does "List eKupi.hr deals" do?

List the reduced products of eKupi.hr, the Croatian online shop, from its outlet ("Kupkov Outlet"): one page of 25 products with their id, name, URL, price and the struck-through price before the discount in euros, picture, rating, delivery line and badges. Without tab it reads the whole outlet; tabs lists the outlet's sections (its categories and the damaged or unpacked goods categories) with the id to pass back as tab. Sort and paging as the site offers them. When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list eKupi.hr deals on ekupi.hr?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/list_deals

### Is there a ekupi.hr API to list eKupi.hr deals?

You do not need one. "List eKupi.hr deals" drives the real ekupi.hr pages in a browser, so it works whether or not ekupi.hr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_name, has_next_page, total_results.

### Do I need to be logged in to ekupi.hr?

No. It only uses pages of ekupi.hr that are reachable without signing in.

### Does it change anything on ekupi.hr, or only read data?

It only reads. It looks things up on ekupi.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ekupi.hr/list_deals
