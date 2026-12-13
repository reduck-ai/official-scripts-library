# List ASUS store deals

Automatically list ASUS store deals on asus.com. List the products on the deals pages of the ASUS store of one country (asus.com/<country>/deals). Set country to the shopper's country: us (default), uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu or ro; prices, currency and deals are those of that store. Each deal gives the product id, name, URL, images, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, deal label, badges, category, series, size and the store's button with its link. Without a tab it reads the Top Deals page, which shows a few products per category; pass a tab id from tabs (the tabs differ by country, for example laptops, outlet) to read one tab, 20 products per page, with next_cursor passed back as cursor for the next ones. The cards show no stock, delivery, condition or rating: those fields are null. A product the store shows without a reduced price has list_price null; a product with no store price in that country has price null.

- Site: asus.com
- Address: `reduck/asus.com/list_deals`
- Updated: 2026-12-12 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab, by its id from tabs (for example laptops, displays-desktops, accessories). Omit for the Top Deals page.
- `page` (integer, optional): Page of a category tab, 20 products each; next_page of the previous call. Not read when cursor is given.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first page. The Top Deals page has one page.
- `country` (string, optional): The ASUS store to read, by the code of its country site: us (United States, default), uk (United Kingdom), de (Germany), fr (France), nl (Netherlands), it (Italy), es (Spain), be-nl and be-fr (Belgium, in Dutch or in French), pt (Portugal), fi (Finland), pl (Poland), se (Sweden), dk (Denmark), cz (Czech Republic), hu (Hungary), ro (Romania). Prices, currency and deals are those of that store.

## Output

- `tab` (string, required): The tab read (all-deals for Top Deals).
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `country` (string, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page. Null on the last page.
- `page` (integer, optional)
- `next_page` (integer | null, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "List ASUS store deals" do?

List the products on the deals pages of the ASUS store of one country (asus.com/<country>/deals). Set country to the shopper's country: us (default), uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu or ro; prices, currency and deals are those of that store. Each deal gives the product id, name, URL, images, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, deal label, badges, category, series, size and the store's button with its link. Without a tab it reads the Top Deals page, which shows a few products per category; pass a tab id from tabs (the tabs differ by country, for example laptops, outlet) to read one tab, 20 products per page, with next_cursor passed back as cursor for the next ones. The cards show no stock, delivery, condition or rating: those fields are null. A product the store shows without a reduced price has list_price null; a product with no store price in that country has price null.

### How do I automatically list ASUS store deals on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals

### Is there a asus.com API to list ASUS store deals?

You do not need one. "List ASUS store deals" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, cursor, country.

### What does it return?

It returns tab, url, page, tabs, deals, country, next_page, next_cursor, total_count.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/list_deals
