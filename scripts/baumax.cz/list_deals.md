# List Baumax.cz deals

Automatically list Baumax.cz deals on baumax.cz. List the products that the Czech DIY and furniture store Baumax.cz sells below their regular price, one page of 36 at a time: each product's id, name, URL, price in Czech crowns with its unit, regular price, lowest price of the last 30 days, picture and deal label (for example Akce or Výprodej). Without tab it reads the special offers page (Akční nabídka). tabs lists the deals pages of the shop's menu, such as the clearance (Výprodej): pass an id back as tab. Optional: a category by the id from categories, a price range, a text to look for, the delivery lead time and the site's sort orders. Pass next_page back as page for the next page; it is null on the last one. A page with no deal returns an empty list. Products no longer sold online come at the end of the list, with can_add_to_cart false.

- Site: baumax.cz
- Address: `reduck/baumax.cz/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baumax.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baumax.cz/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the special offers (Akční nabídka).
- `page` (integer, optional): Page of the list, 36 products a page: next_page of the previous call.
- `sort` (string, optional): Sort order: pd (most popular, the default), cg (price ascending), cd (price descending), ng (name A to Z), nd (name Z to A), rg (shortest lead time first), rd (longest lead time first).
- `query` (string, optional): Keep the deals that match this text.
- `category` (string, optional): Keep one category, by its id from categories (for example 2154-nabytek).
- `maxPrice` (number, optional): Highest price, in Czech crowns.
- `minPrice` (number, optional): Lowest price, in Czech crowns.
- `lead_time` (array, optional): Expected lead time: cca-24-hodin (click and collect), cca-5-pracovnich-dnu (about 5 working days), cca-10-pracovnich-dnu (about 10), vice-nez-10-pracovnich-dnu (more than 10).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)
- `categories` (array, required)
- `total_pages` (integer, required)

## FAQ

### What does "List Baumax.cz deals" do?

List the products that the Czech DIY and furniture store Baumax.cz sells below their regular price, one page of 36 at a time: each product's id, name, URL, price in Czech crowns with its unit, regular price, lowest price of the last 30 days, picture and deal label (for example Akce or Výprodej). Without tab it reads the special offers page (Akční nabídka). tabs lists the deals pages of the shop's menu, such as the clearance (Výprodej): pass an id back as tab. Optional: a category by the id from categories, a price range, a text to look for, the delivery lead time and the site's sort orders. Pass next_page back as page for the next page; it is null on the last one. A page with no deal returns an empty list. Products no longer sold online come at the end of the list, with can_add_to_cart false.

### How do I automatically list Baumax.cz deals on baumax.cz?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/list_deals

### Is there a baumax.cz API to list Baumax.cz deals?

You do not need one. "List Baumax.cz deals" drives the real baumax.cz pages in a browser, so it works whether or not baumax.cz offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, query, category, maxPrice, minPrice, lead_time.

### What does it return?

It returns tab, url, page, tabs, deals, next_page, categories, total_pages.

### Do I need to be logged in to baumax.cz?

No. It only uses pages of baumax.cz that are reachable without signing in.

### Does it change anything on baumax.cz, or only read data?

It only reads. It looks things up on baumax.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baumax.cz/list_deals
