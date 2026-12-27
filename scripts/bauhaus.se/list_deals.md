# List BAUHAUS Sweden deals

Automatically list BAUHAUS Sweden deals on bauhaus.se. List the products bauhaus.se, the Swedish DIY and garden store, sells now below their ordinary price, one page of 35 at a time, in the site's order. The default place is the shop's campaign products (Kampanj). tabs lists the places: all campaign products, the bargain corner (Utvalda fynd) and each department that has campaign products now, such as Utförsäljning jul; pass an id back as tab to read that place. Each deal has its article number, link, name, brand, price and ordinary price in SEK, the saving, the last day of the campaign price, badges, picture, online stock line and rating on 5. For goods sold by measure, such as floors, both prices are per price_unit and item_price is the price of one item. list_price is null on the few products whose card shows no ordinary price. A tab that is not in tabs is refused with the list of the ones online. A page past the last one returns an empty list. Texts are in Swedish.

- Site: bauhaus.se
- Address: `reduck/bauhaus.se/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.se/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/list_deals
```

## Input

- `tab` (string, optional): The id of a place, from tabs. Without it, all campaign products.
- `page` (integer, optional)
- `limit` (integer, optional): Maximum number of deals to return from the page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List BAUHAUS Sweden deals" do?

List the products bauhaus.se, the Swedish DIY and garden store, sells now below their ordinary price, one page of 35 at a time, in the site's order. The default place is the shop's campaign products (Kampanj). tabs lists the places: all campaign products, the bargain corner (Utvalda fynd) and each department that has campaign products now, such as Utförsäljning jul; pass an id back as tab to read that place. Each deal has its article number, link, name, brand, price and ordinary price in SEK, the saving, the last day of the campaign price, badges, picture, online stock line and rating on 5. For goods sold by measure, such as floors, both prices are per price_unit and item_price is the price of one item. list_price is null on the few products whose card shows no ordinary price. A tab that is not in tabs is refused with the list of the ones online. A page past the last one returns an empty list. Texts are in Swedish.

### How do I automatically list BAUHAUS Sweden deals on bauhaus.se?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/list_deals

### Is there a bauhaus.se API to list BAUHAUS Sweden deals?

You do not need one. "List BAUHAUS Sweden deals" drives the real bauhaus.se pages in a browser, so it works whether or not bauhaus.se offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, page, tabs, deals, total, currency, page_count, has_next_page.

### Do I need to be logged in to bauhaus.se?

No. It only uses pages of bauhaus.se that are reachable without signing in.

### Does it change anything on bauhaus.se, or only read data?

It only reads. It looks things up on bauhaus.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.se/list_deals
