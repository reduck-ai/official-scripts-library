# List Dollar General deals

Automatically list Dollar General deals on dollargeneral.com. List the products of a Dollar General (dollargeneral.com) sale page, first page (24), as the site shows them for its store: each product's URL, UPC, name, price, price before the discount when the site shows one, picture, rating, review count and the deals it names (offers such as "2 FOR $9", digital coupons). Also returns the sale pages of the site's On Sale section as tabs: pass one id back as tab to read that page. Without tab, reads Week Long Deals when the site has it, else the first sale page. Sale pages change each week.

- Site: dollargeneral.com
- Address: `reduck/dollargeneral.com/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dollargeneral.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example week-long-deals). Omit for the default page.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `store` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Dollar General deals" do?

List the products of a Dollar General (dollargeneral.com) sale page, first page (24), as the site shows them for its store: each product's URL, UPC, name, price, price before the discount when the site shows one, picture, rating, review count and the deals it names (offers such as "2 FOR $9", digital coupons). Also returns the sale pages of the site's On Sale section as tabs: pass one id back as tab to read that page. Without tab, reads Week Long Deals when the site has it, else the first sale page. Sale pages change each week.

### How do I automatically list Dollar General deals on dollargeneral.com?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/list_deals

### Is there a dollargeneral.com API to list Dollar General deals?

You do not need one. "List Dollar General deals" drives the real dollargeneral.com pages in a browser, so it works whether or not dollargeneral.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, store, total_results.

### Do I need to be logged in to dollargeneral.com?

No. It only uses pages of dollargeneral.com that are reachable without signing in.

### Does it change anything on dollargeneral.com, or only read data?

It only reads. It looks things up on dollargeneral.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dollargeneral.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dollargeneral.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dollargeneral.com/list_deals
