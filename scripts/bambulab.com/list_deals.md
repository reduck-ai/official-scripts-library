# List Bambu Lab store deals

Automatically list Bambu Lab store deals on bambulab.com. List the reduced products of the Bambu Lab US store's sale page, the one its menu links to (for example the Holiday Sale): each deal's product id and URL (which Get Bambu Lab store product takes), its sku and variant, the card's title, price in US dollars and struck-through price with its label (for example "Typical Price"), whether the card writes "From" before the price, the discount as the card writes it (for example "$40 OFF" or "15% OFF"), the card's badges, its picture, and for flash sales the share sold and whether it is sold out. tabs lists the sections of the sale page (for example 3D Printer, Filaments, Accessories) with their ids: pass one as tab to read that section only. Filaments that are only cheaper when bought in bulk (a price per piece for 10 or more) are not listed: Get Bambu Lab store product gives their bulk prices. Offers shown as banners (gifts, bulk discounts) give no deal, and neither do products without a lower price. sale_page is the page read; it changes with each sale. When the menu links to no sale page, deals and tabs are empty.

- Site: bambulab.com
- Address: `reduck/bambulab.com/list_deals`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bambulab.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bambulab.com/list_deals
```

## Input

- `tab` (string, optional): A section of the sale page, by its id from tabs (for example flashsale). Omit for every section.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `sale_page` (string | null, required)
- `tab` (string | null, optional)
- `sale_name` (string | null, optional)

## FAQ

### What does "List Bambu Lab store deals" do?

List the reduced products of the Bambu Lab US store's sale page, the one its menu links to (for example the Holiday Sale): each deal's product id and URL (which Get Bambu Lab store product takes), its sku and variant, the card's title, price in US dollars and struck-through price with its label (for example "Typical Price"), whether the card writes "From" before the price, the discount as the card writes it (for example "$40 OFF" or "15% OFF"), the card's badges, its picture, and for flash sales the share sold and whether it is sold out. tabs lists the sections of the sale page (for example 3D Printer, Filaments, Accessories) with their ids: pass one as tab to read that section only. Filaments that are only cheaper when bought in bulk (a price per piece for 10 or more) are not listed: Get Bambu Lab store product gives their bulk prices. Offers shown as banners (gifts, bulk discounts) give no deal, and neither do products without a lower price. sale_page is the page read; it changes with each sale. When the menu links to no sale page, deals and tabs are empty.

### How do I automatically list Bambu Lab store deals on bambulab.com?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/list_deals

### Is there a bambulab.com API to list Bambu Lab store deals?

You do not need one. "List Bambu Lab store deals" drives the real bambulab.com pages in a browser, so it works whether or not bambulab.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, tabs, deals, currency, sale_name, sale_page.

### Do I need to be logged in to bambulab.com?

No. It only uses pages of bambulab.com that are reachable without signing in.

### Does it change anything on bambulab.com, or only read data?

It only reads. It looks things up on bambulab.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bambulab.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bambulab.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bambulab.com/list_deals
