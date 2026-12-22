# List emag.ro deals

Automatically list emag.ro deals on emag.ro. List the products of emag.ro's deals page, the one its menu opens as "Oferta Zilei" (during a sale, the campaign page such as XMAS Deals), one page of about 60 at a time: each product's code, name, link, picture, price in lei, the price before the discount with its label as the card writes it (PRP, or a struck lowest price), the discount badge (-11%), the campaign badge (XMAS Deals), rating, review count and the card's delivery line. Returns the page's tabs (the campaign's categories and subcategories): pass a tab's id as tab to read that tab only. A card without a price before a discount is listed too, with list_price null. Stop paging when has_next_page is false.

- Site: emag.ro
- Address: `reduck/emag.ro/list_deals`
- Updated: 2026-12-20 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emag.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emag.ro/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs (a /label/... path with its campaign parameter). Omit for the page the menu's Oferta Zilei link opens.
- `page` (integer, optional): Result page, 1 for the first. About 60 products per page.

## Output

- `tab` (string | null, required): The id of the tab read.
- `url` (string, required): The page read, as the browser ended on it.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The listing's heading (Espressoare automate).
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List emag.ro deals" do?

List the products of emag.ro's deals page, the one its menu opens as "Oferta Zilei" (during a sale, the campaign page such as XMAS Deals), one page of about 60 at a time: each product's code, name, link, picture, price in lei, the price before the discount with its label as the card writes it (PRP, or a struck lowest price), the discount badge (-11%), the campaign badge (XMAS Deals), rating, review count and the card's delivery line. Returns the page's tabs (the campaign's categories and subcategories): pass a tab's id as tab to read that tab only. A card without a price before a discount is listed too, with list_price null. Stop paging when has_next_page is false.

### How do I automatically list emag.ro deals on emag.ro?

Ask an AI agent connected to Reduck to run reduck/emag.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.ro/list_deals

### Is there a emag.ro API to list emag.ro deals?

You do not need one. "List emag.ro deals" drives the real emag.ro pages in a browser, so it works whether or not emag.ro offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, has_next_page, total_results.

### Do I need to be logged in to emag.ro?

No. It only uses pages of emag.ro that are reachable without signing in.

### Does it change anything on emag.ro, or only read data?

It only reads. It looks things up on emag.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emag.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emag.ro/list_deals
