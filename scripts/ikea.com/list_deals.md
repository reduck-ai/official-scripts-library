# List IKEA France deals

Automatically list IKEA France deals on ikea.com. List the products IKEA France (ikea.com/fr/fr, prices in euros) sells below their earlier price, from one of its deals pages: limited-time offers (the default), IKEA Family offers, lowered prices and last chance items. Returns one page of 24 at a time: the total, whether another page exists, the deals pages as tabs, and for each product its article number, name, type, size, link, picture, price and the earlier price with the site's labels, the discount, the deal label, the dates the price holds, rating and colors. A Family price is the member price: a guest pays the earlier price. Pass a tab id from tabs to read another deals page, and page for the next page. When IKEA refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ikea.com
- Address: `reduck/ikea.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ikea.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ikea.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from tabs: limited-time-offers (Offres à durée limitée), family-offers (Offres IKEA Family), lower-price (Prix baissé), last-chance (Dernière chance).
- `page` (integer, optional): Page of results, 24 products per page, starting at 1.
- `sort` (string, optional): Sort order of the site.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List IKEA France deals" do?

List the products IKEA France (ikea.com/fr/fr, prices in euros) sells below their earlier price, from one of its deals pages: limited-time offers (the default), IKEA Family offers, lowered prices and last chance items. Returns one page of 24 at a time: the total, whether another page exists, the deals pages as tabs, and for each product its article number, name, type, size, link, picture, price and the earlier price with the site's labels, the discount, the deal label, the dates the price holds, rating and colors. A Family price is the member price: a guest pays the earlier price. Pass a tab id from tabs to read another deals page, and page for the next page. When IKEA refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list IKEA France deals on ikea.com?

Ask an AI agent connected to Reduck to run reduck/ikea.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ikea.com/list_deals

### Is there a ikea.com API to list IKEA France deals?

You do not need one. "List IKEA France deals" drives the real ikea.com pages in a browser, so it works whether or not ikea.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to ikea.com?

No. It only uses pages of ikea.com that are reachable without signing in.

### Does it change anything on ikea.com, or only read data?

It only reads. It looks things up on ikea.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ikea.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ikea.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ikea.com/list_deals
