# List AO.com deals

Automatically list AO.com deals on ao.com. List the products of AO.com's deals pages (UK electricals). Without tab, reads All deals; tabs gives the deals pages of AO's Deals hub (Cooling deals, Member deals, Clearance and the others of the day), each with the id to pass back as tab. Paging, page size (12, 30 or 60) and AO's sort orders as on its listings. Each deal has id, url, name, brand, price (non-member price), list_price with its label (Was or RRP), member_price (AO member price), images, availability, rating, review_count, shipping_price, delivery, price_with_delivery, energy_rating, features, category and colour; prices in GBP. A product of a deals page may show no price before discount (a member-only saving): its list_price is null. When ao.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: ao.com
- Address: `reduck/ao.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ao.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ao.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example deals/24/99 (All deals) or clearance/24/99. Omit for All deals.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): A sort key from sort_options of an earlier call, for example productstate,-aol_discountpercentage (discount %). Omit for AO's default order.
- `page_size` (integer, optional): Products per page: 12, 30 or 60.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `page_size` (integer | null, optional)
- `sort_options` (array, optional)

## FAQ

### What does "List AO.com deals" do?

List the products of AO.com's deals pages (UK electricals). Without tab, reads All deals; tabs gives the deals pages of AO's Deals hub (Cooling deals, Member deals, Clearance and the others of the day), each with the id to pass back as tab. Paging, page size (12, 30 or 60) and AO's sort orders as on its listings. Each deal has id, url, name, brand, price (non-member price), list_price with its label (Was or RRP), member_price (AO member price), images, availability, rating, review_count, shipping_price, delivery, price_with_delivery, energy_rating, features, category and colour; prices in GBP. A product of a deals page may show no price before discount (a member-only saving): its list_price is null. When ao.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list AO.com deals on ao.com?

Ask an AI agent connected to Reduck to run reduck/ao.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/list_deals

### Is there a ao.com API to list AO.com deals?

You do not need one. "List AO.com deals" drives the real ao.com pages in a browser, so it works whether or not ao.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, page_size, sort_options, has_next_page.

### Do I need to be logged in to ao.com?

No. It only uses pages of ao.com that are reachable without signing in.

### Does it change anything on ao.com, or only read data?

It only reads. It looks things up on ao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ao.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ao.com/list_deals
