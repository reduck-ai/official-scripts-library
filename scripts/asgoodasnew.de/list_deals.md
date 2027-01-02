# List asgoodasnew.de deals

Automatically list asgoodasnew.de deals on asgoodasnew.de. List the deals of asgoodasnew.de, the German shop of refurbished electronics: the products of its "Deals & Gutscheine" page (the Deals link of its menu), or of its Outlet ("Technik zum Sparpreis"), with the tab arg. Each deal is one product card, with the offer it lists first in stock (condition, price without a voucher, the price with the voucher when the card shows one) and every condition it lists in variants. tabs gives the places the script can read. The deals page changes with each campaign; an empty deals list means the page shows no product now.

- Site: asgoodasnew.de
- Address: `reduck/asgoodasnew.de/list_deals`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asgoodasnew.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/list_deals
```

## Input

- `tab` (string, optional): The place to read, from tabs: deals (the Deals & Gutscheine page, the default) or outlet.
- `page` (integer, optional): Page of the outlet, 12 products a page. The deals page has one page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List asgoodasnew.de deals" do?

List the deals of asgoodasnew.de, the German shop of refurbished electronics: the products of its "Deals & Gutscheine" page (the Deals link of its menu), or of its Outlet ("Technik zum Sparpreis"), with the tab arg. Each deal is one product card, with the offer it lists first in stock (condition, price without a voucher, the price with the voucher when the card shows one) and every condition it lists in variants. tabs gives the places the script can read. The deals page changes with each campaign; an empty deals list means the page shows no product now.

### How do I automatically list asgoodasnew.de deals on asgoodasnew.de?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/list_deals

### Is there a asgoodasnew.de API to list asgoodasnew.de deals?

You do not need one. "List asgoodasnew.de deals" drives the real asgoodasnew.de pages in a browser, so it works whether or not asgoodasnew.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to asgoodasnew.de?

No. It only uses pages of asgoodasnew.de that are reachable without signing in.

### Does it change anything on asgoodasnew.de, or only read data?

It only reads. It looks things up on asgoodasnew.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asgoodasnew.de/list_deals
