# List Centrepoint deals

Automatically list Centrepoint deals on centrepointstores.com. List the products Centrepoint (centrepointstores.com) sells now below their regular price, one page of up to 84 at a time. tabs gives the outlet and sale sections of the site's menu (for example "Men / Outlet", "Sports / Women / SALE"), each with an id to pass back as tab; without tab, the first section is read. Each deal has its product_id (Get Centrepoint product takes it), link, name, brand, price, the struck-through list_price, currency, picture, colours and badges, with total_results, total_pages and has_next_page. Reads the Saudi Arabia store unless country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. The sections change with the site's sales: an unknown tab is refused with the list of the current ones. A section with no reduced product today, and a page past the last one, return an empty list.

- Site: centrepointstores.com
- Address: `reduck/centrepointstores.com/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centrepointstores.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/list_deals
```

## Input

- `tab` (string, optional): A deals section, by its id from tabs. Default: the first section of the site's menu.
- `page` (integer, optional): Page of the section, 84 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance, recent-products (new arrivals), discount, price (low to high), price-revers (high to low).
- `country` (string, optional): Country to shop in, as a code from the site's country picker: SA (default), AE, BH, KW, QA or OM.
- `language` (string, optional): Language of the store: en or ar.

## Output

- `tab` (string | null, required): The section read. Null when the menu has no deals section today.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `country` (string, required)
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null past the last page, where the site gives no count.

## FAQ

### What does "List Centrepoint deals" do?

List the products Centrepoint (centrepointstores.com) sells now below their regular price, one page of up to 84 at a time. tabs gives the outlet and sale sections of the site's menu (for example "Men / Outlet", "Sports / Women / SALE"), each with an id to pass back as tab; without tab, the first section is read. Each deal has its product_id (Get Centrepoint product takes it), link, name, brand, price, the struck-through list_price, currency, picture, colours and badges, with total_results, total_pages and has_next_page. Reads the Saudi Arabia store unless country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. The sections change with the site's sales: an unknown tab is refused with the list of the current ones. A section with no reduced product today, and a page past the last one, return an empty list.

### How do I automatically list Centrepoint deals on centrepointstores.com?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/list_deals

### Is there a centrepointstores.com API to list Centrepoint deals?

You do not need one. "List Centrepoint deals" drives the real centrepointstores.com pages in a browser, so it works whether or not centrepointstores.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, country, language.

### What does it return?

It returns tab, url, page, tabs, deals, country, total_pages, has_next_page, total_results.

### Do I need to be logged in to centrepointstores.com?

No. It only uses pages of centrepointstores.com that are reachable without signing in.

### Does it change anything on centrepointstores.com, or only read data?

It only reads. It looks things up on centrepointstores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centrepointstores.com/list_deals
