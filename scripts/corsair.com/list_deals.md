# List Corsair deals

Automatically list Corsair deals on corsair.com. List the reduced products of Corsair's own shop (corsair.com), one page at a time. By default, the products of its special offers; with tab, the reduced products of one category of the site's menu (mouse pads, gaming PCs, monitors, certified refurbished), by the id that tabs returns. Each deal has its SKU, link, name, price, price before the discount, currency, picture, badges and stock status. next_page gives the page to ask next, null on the last one. country sets the store, with its language, currency and prices; the default is Germany. A place with no reduced product today returns an empty list. total_count also counts reduced products that Corsair does not sell in the store, which are left out of deals, so a page can hold fewer deals than its limit. An unknown tab fails with an error that lists the tabs.

- Site: corsair.com
- Address: `reduck/corsair.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/corsair.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/corsair.com/list_deals
```

## Input

- `tab` (string, optional): A place to read, by its id from tabs. Omit for the special offers.
- `page` (integer, optional): Result page.
- `limit` (integer, optional): Products per page.
- `country` (string, optional): The country to deliver to, as a two-letter code (DE, FR, GB, US, CH, SE, JP). It sets the store, its language, currency and prices. An EU country with no store of its own (NL, AT, BE) gets the Europe store. Default DE.

## Output

- `tabs` (array, required): The special offers and the categories of the site's menu, each read with its reduced products only.
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `next_page` (integer | null, optional)
- `total_count` (integer, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "List Corsair deals" do?

List the reduced products of Corsair's own shop (corsair.com), one page at a time. By default, the products of its special offers; with tab, the reduced products of one category of the site's menu (mouse pads, gaming PCs, monitors, certified refurbished), by the id that tabs returns. Each deal has its SKU, link, name, price, price before the discount, currency, picture, badges and stock status. next_page gives the page to ask next, null on the last one. country sets the store, with its language, currency and prices; the default is Germany. A place with no reduced product today returns an empty list. total_count also counts reduced products that Corsair does not sell in the store, which are left out of deals, so a page can hold fewer deals than its limit. An unknown tab fails with an error that lists the tabs.

### How do I automatically list Corsair deals on corsair.com?

Ask an AI agent connected to Reduck to run reduck/corsair.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/list_deals

### Is there a corsair.com API to list Corsair deals?

You do not need one. "List Corsair deals" drives the real corsair.com pages in a browser, so it works whether or not corsair.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit, country.

### What does it return?

It returns tab, url, page, tabs, deals, next_page, total_count, total_pages.

### Do I need to be logged in to corsair.com?

No. It only uses pages of corsair.com that are reachable without signing in.

### Does it change anything on corsair.com, or only read data?

It only reads. It looks things up on corsair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/corsair.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/corsair.com/list_deals
