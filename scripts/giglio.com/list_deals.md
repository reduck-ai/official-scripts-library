# List GIGLIO.COM deals

Automatically list GIGLIO.COM deals on giglio.com. List the products of GIGLIO.COM's current sale (Italian store, prices in euros), 120 a page: without tab, the sale page that the site's banner links to today; with tab, one of the places listed in tabs (the whole sale, or its women, men or kids section). Each deal has product_id, url (which Get GIGLIO.COM product takes), brand, name, price, list_price and discount (for example "-40%") as the card shows them, currency, images, availability, in_stock, badge and sizes. A product of the sale page that shows no reduced price has list_price and discount null. Returns tabs (id and name), the page title, the count as shown and has_next_page; sort takes the site's orders (DISCOUNT for the highest discount first). Tab ids change with each sale: take them from a run without tab.

- Site: giglio.com
- Address: `reduck/giglio.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/giglio.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/giglio.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs of an earlier run. Omit for the sale page the site links to today.
- `page` (integer, optional)
- `sort` (string, optional): Sort order: relevance (default), lowest price, highest price, latest arrivals, highest discount.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results_text` (string | null, optional)

## FAQ

### What does "List GIGLIO.COM deals" do?

List the products of GIGLIO.COM's current sale (Italian store, prices in euros), 120 a page: without tab, the sale page that the site's banner links to today; with tab, one of the places listed in tabs (the whole sale, or its women, men or kids section). Each deal has product_id, url (which Get GIGLIO.COM product takes), brand, name, price, list_price and discount (for example "-40%") as the card shows them, currency, images, availability, in_stock, badge and sizes. A product of the sale page that shows no reduced price has list_price and discount null. Returns tabs (id and name), the page title, the count as shown and has_next_page; sort takes the site's orders (DISCOUNT for the highest discount first). Tab ids change with each sale: take them from a run without tab.

### How do I automatically list GIGLIO.COM deals on giglio.com?

Ask an AI agent connected to Reduck to run reduck/giglio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/list_deals

### Is there a giglio.com API to list GIGLIO.COM deals?

You do not need one. "List GIGLIO.COM deals" drives the real giglio.com pages in a browser, so it works whether or not giglio.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results_text.

### Do I need to be logged in to giglio.com?

No. It only uses pages of giglio.com that are reachable without signing in.

### Does it change anything on giglio.com, or only read data?

It only reads. It looks things up on giglio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/giglio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/giglio.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/giglio.com/list_deals
