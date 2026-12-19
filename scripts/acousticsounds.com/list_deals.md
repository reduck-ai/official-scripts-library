# List Acoustic Sounds deals

Automatically list Acoustic Sounds deals on acousticsounds.com. List the reduced products of the Acoustic Sounds store: its clearance sections of records and discs sold with a damaged cover or case (vinyl LPs by default, or CDs, SACDs and DVDs by tab), one page at a time. Each product gives its id, URL, name, catalogue number, category, label, price in US dollars, original price and its label when the store shows one, the discount note, availability, condition and picture. A product without an original price can appear in a section; its list_price is null. Returns the sections in tabs, the total count and has_next_page. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: acousticsounds.com
- Address: `reduck/acousticsounds.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acousticsounds.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/list_deals
```

## Input

- `tab` (string, optional): The section, by its id from tabs: 170 vinyl LPs with a damaged cover (the default), 339 CDs, 338 SACDs, 411 DVDs with a damaged case.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: rank_i asc (top sellers, the default), price_d asc and price_d desc (lowest and highest price), titlename_s asc and desc (title A-Z, Z-A), artist_s asc and desc (artist A-Z, Z-A), preownedbinmodified2_dt desc (latest added).
- `per_page` (integer, optional): Products per page, as the store offers them.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Acoustic Sounds deals" do?

List the reduced products of the Acoustic Sounds store: its clearance sections of records and discs sold with a damaged cover or case (vinyl LPs by default, or CDs, SACDs and DVDs by tab), one page at a time. Each product gives its id, URL, name, catalogue number, category, label, price in US dollars, original price and its label when the store shows one, the discount note, availability, condition and picture. A product without an original price can appear in a section; its list_price is null. Returns the sections in tabs, the total count and has_next_page. When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Acoustic Sounds deals on acousticsounds.com?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/list_deals

### Is there a acousticsounds.com API to list Acoustic Sounds deals?

You do not need one. "List Acoustic Sounds deals" drives the real acousticsounds.com pages in a browser, so it works whether or not acousticsounds.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, per_page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to acousticsounds.com?

No. It only uses pages of acousticsounds.com that are reachable without signing in.

### Does it change anything on acousticsounds.com, or only read data?

It only reads. It looks things up on acousticsounds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acousticsounds.com/list_deals
