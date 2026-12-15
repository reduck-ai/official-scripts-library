# List Jomashop deals

Automatically list Jomashop deals on jomashop.com. List the products of a Jomashop sale event (its Sale page: for example "Omega Super Sale", "Holiday Sale: Sunglasses", "Clearance Sale"), 60 per page. Returns every sale event of the Sale page in tabs, each with its id, name and subtitle as the page writes them ("Up to 60% Off"), and the products of one event in deals: URL, SKU, brand, name, price, asking price before the coupon, retail price, discount label, coupon amount and code, stock status and picture. price is the bold price of the card: after coupon when the card shows a coupon, else the asking price. Without tab, it reads the first event of the Sale page. Pass page for the next page; has_next_page says when to stop. Prices are in US dollars. The events change with Jomashop's sales: take tab ids from tabs.

- Site: jomashop.com
- Address: `reduck/jomashop.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jomashop.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jomashop.com/list_deals
```

## Input

- `tab` (string, optional): A sale event, by its id from tabs (for example "omega-sale-event.html"). Omit for the first event of the Sale page.
- `page` (integer, optional): Result page, 1-based (60 products a page).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `page` (integer, optional)
- `tab_label` (string | null, optional)

## FAQ

### What does "List Jomashop deals" do?

List the products of a Jomashop sale event (its Sale page: for example "Omega Super Sale", "Holiday Sale: Sunglasses", "Clearance Sale"), 60 per page. Returns every sale event of the Sale page in tabs, each with its id, name and subtitle as the page writes them ("Up to 60% Off"), and the products of one event in deals: URL, SKU, brand, name, price, asking price before the coupon, retail price, discount label, coupon amount and code, stock status and picture. price is the bold price of the card: after coupon when the card shows a coupon, else the asking price. Without tab, it reads the first event of the Sale page. Pass page for the next page; has_next_page says when to stop. Prices are in US dollars. The events change with Jomashop's sales: take tab ids from tabs.

### How do I automatically list Jomashop deals on jomashop.com?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/list_deals

### Is there a jomashop.com API to list Jomashop deals?

You do not need one. "List Jomashop deals" drives the real jomashop.com pages in a browser, so it works whether or not jomashop.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_label, has_next_page, total_results.

### Do I need to be logged in to jomashop.com?

No. It only uses pages of jomashop.com that are reachable without signing in.

### Does it change anything on jomashop.com, or only read data?

It only reads. It looks things up on jomashop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jomashop.com/list_deals
