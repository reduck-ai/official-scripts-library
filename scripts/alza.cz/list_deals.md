# List Alza.cz deals

Automatically list Alza.cz deals on alza.cz. List the products Alza.cz sells at a sale price, one page of a listing at a time (prices in Czech crowns). Without a tab it reads the first place of the site's catalog menu, where Alza puts its current sale event (for example Alza dny); with a tab (an id from tabs: a sale event or a catalog category) it reads that place, with the site's "only sale and good prices" filter on wherever the page offers it. Each product has its id, name, link, price, picture, stock line, rating, review count, condition of a used offer, the price badge (Cenová bomba, Super cena, -33 % z nového) and the line under the price (Ušetříte 4 627,-). Returns tabs, the places of the catalog menu, and whether a next page exists. A tab that is not an Alza category fails with an error.

- Site: alza.cz
- Address: `reduck/alza.cz/list_deals`
- Updated: 2026-12-23 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alza.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alza.cz/list_deals
```

## Input

- `tab` (string, optional): A place of the catalog menu, by its id from tabs (for example 18843445). Omit for the first place of the menu, the site's current sale event.
- `page` (integer, optional): Page of the listing, starting at 1.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required): The address of the listing the site showed.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `hasNextPage` (boolean, required)
- `sale_filter` (boolean, required): True when the page offers the filter of sale and good prices and it is on; false on a sale event page, which offers none.

## FAQ

### What does "List Alza.cz deals" do?

List the products Alza.cz sells at a sale price, one page of a listing at a time (prices in Czech crowns). Without a tab it reads the first place of the site's catalog menu, where Alza puts its current sale event (for example Alza dny); with a tab (an id from tabs: a sale event or a catalog category) it reads that place, with the site's "only sale and good prices" filter on wherever the page offers it. Each product has its id, name, link, price, picture, stock line, rating, review count, condition of a used offer, the price badge (Cenová bomba, Super cena, -33 % z nového) and the line under the price (Ušetříte 4 627,-). Returns tabs, the places of the catalog menu, and whether a next page exists. A tab that is not an Alza category fails with an error.

### How do I automatically list Alza.cz deals on alza.cz?

Ask an AI agent connected to Reduck to run reduck/alza.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alza.cz/list_deals

### Is there a alza.cz API to list Alza.cz deals?

You do not need one. "List Alza.cz deals" drives the real alza.cz pages in a browser, so it works whether or not alza.cz offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, hasNextPage, sale_filter.

### Do I need to be logged in to alza.cz?

No. It only uses pages of alza.cz that are reachable without signing in.

### Does it change anything on alza.cz, or only read data?

It only reads. It looks things up on alza.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alza.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alza.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alza.cz/list_deals
