# List AutoZone Mexico deals

Automatically list AutoZone Mexico deals on autozone.com.mx. List the products of a deals page of autozone.com.mx, 24 at a time, with price in Mexican pesos, price before the discount, the saving the card writes, rating, picture and pickup line. Without tab, it reads the clearance page (liquidacion), where the site marks products as clearance and seldom shows a former price. tabs lists every deals page the site links to: pass one of its ids as tab to read that page, for example a seasonal one, where most products show the price before the discount. Products under a second-item or bundle offer have no reduced price of their own: list_price is null and promotion_available is true. Deals pages change with AutoZone's promotions; one with no product returns an empty list, and one that is over is refused with the ids there are now. zipCode, a postcode of Mexico, sets the nearest store (default: a store in central Mexico City).

- Site: autozone.com.mx
- Address: `reduck/autozone.com.mx/list_deals`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: liquidacion, the clearance page.
- `page` (integer, optional): Page of the deals page, 24 products each. has_next_page says when to stop.
- `zipCode` (string, optional): A postcode of Mexico (64000): the store the site's finder lists first for it sets prices and stock. Default: a store in central Mexico City.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `ships_to` (string | null, required): The store the page names: prices and stock are for it.
- `tab_label` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List AutoZone Mexico deals" do?

List the products of a deals page of autozone.com.mx, 24 at a time, with price in Mexican pesos, price before the discount, the saving the card writes, rating, picture and pickup line. Without tab, it reads the clearance page (liquidacion), where the site marks products as clearance and seldom shows a former price. tabs lists every deals page the site links to: pass one of its ids as tab to read that page, for example a seasonal one, where most products show the price before the discount. Products under a second-item or bundle offer have no reduced price of their own: list_price is null and promotion_available is true. Deals pages change with AutoZone's promotions; one with no product returns an empty list, and one that is over is refused with the ids there are now. zipCode, a postcode of Mexico, sets the nearest store (default: a store in central Mexico City).

### How do I automatically list AutoZone Mexico deals on autozone.com.mx?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/list_deals

### Is there a autozone.com.mx API to list AutoZone Mexico deals?

You do not need one. "List AutoZone Mexico deals" drives the real autozone.com.mx pages in a browser, so it works whether or not autozone.com.mx offers an API for this.

### What information do I need to provide?

Optional: tab, page, zipCode.

### What does it return?

It returns tab, url, page, tabs, deals, ships_to, tab_label, has_next_page, total_results.

### Do I need to be logged in to autozone.com.mx?

No. It only uses pages of autozone.com.mx that are reachable without signing in.

### Does it change anything on autozone.com.mx, or only read data?

It only reads. It looks things up on autozone.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com.mx/list_deals
