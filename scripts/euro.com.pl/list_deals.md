# List RTV EURO AGD deals

Automatically list RTV EURO AGD deals on euro.com.pl. List the deals of euro.com.pl (RTV EURO AGD, Poland) from its promotions page "Promocje i inne": tabs gives each promotion listing the page links to (id and its banner's label), and deals gives the products of one of them, 20 a page, with the fields of search-products: price in PLN with its label, the price without the code and the code line, the manufacturer's suggested price, the lowest price of the last 30 days, rating, picture, availability and delivery. Pass a tab id from tabs to read that promotion; without it, the first promotion of the page is read. Promotions change with the shop's campaigns: take the ids from a recent call.

- Site: euro.com.pl
- Address: `reduck/euro.com.pl/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euro.com.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/list_deals
```

## Input

- `tab` (string, optional): A promotion by its id from tabs, e.g. /promowane.bhtml?listing=ad-dreame-swiateczne-promocje-1226. Omit for the first promotion of the page.
- `page` (integer, optional): Page of the promotion, 20 products a page.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List RTV EURO AGD deals" do?

List the deals of euro.com.pl (RTV EURO AGD, Poland) from its promotions page "Promocje i inne": tabs gives each promotion listing the page links to (id and its banner's label), and deals gives the products of one of them, 20 a page, with the fields of search-products: price in PLN with its label, the price without the code and the code line, the manufacturer's suggested price, the lowest price of the last 30 days, rating, picture, availability and delivery. Pass a tab id from tabs to read that promotion; without it, the first promotion of the page is read. Promotions change with the shop's campaigns: take the ids from a recent call.

### How do I automatically list RTV EURO AGD deals on euro.com.pl?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/list_deals

### Is there a euro.com.pl API to list RTV EURO AGD deals?

You do not need one. "List RTV EURO AGD deals" drives the real euro.com.pl pages in a browser, so it works whether or not euro.com.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, title, total, currency, has_next_page.

### Do I need to be logged in to euro.com.pl?

No. It only uses pages of euro.com.pl that are reachable without signing in.

### Does it change anything on euro.com.pl, or only read data?

It only reads. It looks things up on euro.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euro.com.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euro.com.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euro.com.pl/list_deals
