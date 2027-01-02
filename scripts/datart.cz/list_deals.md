# List Datart deals

Automatically list Datart deals on datart.cz. List the products of datart.cz's deals listings (Czech electronics shop), one page of 24 at a time: by default its clearance of last pieces (Doprodej posledních kusů), mostly second-hand items. Each product has its name, URL, code, brand, price and the price before the discount with its label as Datart writes it (for a second-hand item the price of the item new, else the lowest price of the last 30 days), the condition (Zánovní, Rozbaleno…), the saving, the discount code flag, picture, rating, flags, stock line, delivery date and the stock in Datart's stores. A product of a listing that is not reduced has no price before the discount. Optional: the sort orders the site offers, a page, and a tab by its id from tabs. The tab aktualni-akce holds no product: its tabs are Datart's current promotions, each a listing to pass back as tab. A promotion that ended is refused. Prices are in Czech crowns (CZK).

- Site: datart.cz
- Address: `reduck/datart.cz/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/datart.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/datart.cz/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs. Omit for the first one, the clearance of last pieces. aktualni-akce is the page of current promotions: it holds no product, and its tabs are the promotions, to pass back as tab (for example aktualni-akce/sleva-produkty-vanoce).
- `page` (integer, optional): Listing page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the tabs above the listing: relevance (Doporučujeme), cheapest (Nejlevnější), most_expensive (Nejdražší), best_selling (Nejprodávanější), biggest_discount (Nejvyšší slevy).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Datart deals" do?

List the products of datart.cz's deals listings (Czech electronics shop), one page of 24 at a time: by default its clearance of last pieces (Doprodej posledních kusů), mostly second-hand items. Each product has its name, URL, code, brand, price and the price before the discount with its label as Datart writes it (for a second-hand item the price of the item new, else the lowest price of the last 30 days), the condition (Zánovní, Rozbaleno…), the saving, the discount code flag, picture, rating, flags, stock line, delivery date and the stock in Datart's stores. A product of a listing that is not reduced has no price before the discount. Optional: the sort orders the site offers, a page, and a tab by its id from tabs. The tab aktualni-akce holds no product: its tabs are Datart's current promotions, each a listing to pass back as tab. A promotion that ended is refused. Prices are in Czech crowns (CZK).

### How do I automatically list Datart deals on datart.cz?

Ask an AI agent connected to Reduck to run reduck/datart.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/list_deals

### Is there a datart.cz API to list Datart deals?

You do not need one. "List Datart deals" drives the real datart.cz pages in a browser, so it works whether or not datart.cz offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to datart.cz?

No. It only uses pages of datart.cz that are reachable without signing in.

### Does it change anything on datart.cz, or only read data?

It only reads. It looks things up on datart.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/datart.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/datart.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/datart.cz/list_deals
