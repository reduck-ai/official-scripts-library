# List Colruyt Belgium deals

Automatically list Colruyt Belgium deals on colruyt.be. List the products in promotion at the Belgian supermarket Colruyt (colruyt.be), in Dutch or French: without tab, every product of the site's promotions filter, 22 a page, most popular first; pass page for the next one while has_next_page is true. tabs lists the site's other deals pages (TOP promo's, fresh products), each with an id: pass it as tab to read all the products of that page at once. Each deal has its id and link (Get Colruyt Belgium product takes both), name, brand, size, price in euros, and what makes it a deal: promo_price when the price itself is reduced, quantity_price when it is cheaper from a quantity, or promotions ("-25%" from 3 items, "2+1") with their dates, which need Colruyt's free Xtra card. The site shows no price before a discount: list_price is null, and with a quantity price, price is the regular one. Prices are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names. A deals page can hold products that store does not sell: is_available is then false and price null.

- Site: colruyt.be
- Address: `reduck/colruyt.be/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/colruyt.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/colruyt.be/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for every product in promotion.
- `page` (integer, optional): Page of 22 products. A tab has one page.
- `language` (string, optional): Language of the site: Dutch or French. Each has its own default store, and its own tab ids.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Colruyt Belgium deals" do?

List the products in promotion at the Belgian supermarket Colruyt (colruyt.be), in Dutch or French: without tab, every product of the site's promotions filter, 22 a page, most popular first; pass page for the next one while has_next_page is true. tabs lists the site's other deals pages (TOP promo's, fresh products), each with an id: pass it as tab to read all the products of that page at once. Each deal has its id and link (Get Colruyt Belgium product takes both), name, brand, size, price in euros, and what makes it a deal: promo_price when the price itself is reduced, quantity_price when it is cheaper from a quantity, or promotions ("-25%" from 3 items, "2+1") with their dates, which need Colruyt's free Xtra card. The site shows no price before a discount: list_price is null, and with a quantity price, price is the regular one. Prices are those of the store Colruyt shows to a visitor who is not signed in, which ships_to names. A deals page can hold products that store does not sell: is_available is then false and price null.

### How do I automatically list Colruyt Belgium deals on colruyt.be?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/list_deals

### Is there a colruyt.be API to list Colruyt Belgium deals?

You do not need one. "List Colruyt Belgium deals" drives the real colruyt.be pages in a browser, so it works whether or not colruyt.be offers an API for this.

### What information do I need to provide?

Optional: tab, page, language.

### What does it return?

It returns tab, url, page, tabs, deals, total_count, has_next_page.

### Do I need to be logged in to colruyt.be?

No. It only uses pages of colruyt.be that are reachable without signing in.

### Does it change anything on colruyt.be, or only read data?

It only reads. It looks things up on colruyt.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/colruyt.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/colruyt.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/colruyt.be/list_deals
