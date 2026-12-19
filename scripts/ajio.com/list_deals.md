# List AJIO deals

Automatically list AJIO deals on ajio.com. List the reduced products of an AJIO (ajio.com, India) department, most reduced first as the store's Discount sort orders them, one page of 45 at a time: for each its code (pass it to Get AJIO product), name, brand, link, image, price and price before discount in Indian rupees, the discount as the store writes it (for example "91% off"), category, rating and rating count. The department is a tab, by its id from tabs (Men, Women, Boys, Girls, Infants; Men by default), or any AJIO category code, the number after /c/ in an ajio.com category link. The store's sort can place a product with no reduction among them: its price before discount and discount are null. AJIO's seasonal sale pages change with each sale and are not read. An unknown category is refused. When AJIO refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ajio.com
- Address: `reduck/ajio.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_deals
```

## Input

- `tab` (string, optional): A department by its id from tabs (8302 Men, 8303 Women, 8305 Boys, 8306 Girls, 8304 Infants), or an AJIO category code (the number after /c/ in an ajio.com category link, e.g. 830216 for Men's Western Wear). Omit for Men.
- `page` (integer, optional): The page of deals, 45 a page, starting at 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `currency` (string, optional)
- `tab_name` (string | null, optional)

## FAQ

### What does "List AJIO deals" do?

List the reduced products of an AJIO (ajio.com, India) department, most reduced first as the store's Discount sort orders them, one page of 45 at a time: for each its code (pass it to Get AJIO product), name, brand, link, image, price and price before discount in Indian rupees, the discount as the store writes it (for example "91% off"), category, rating and rating count. The department is a tab, by its id from tabs (Men, Women, Boys, Girls, Infants; Men by default), or any AJIO category code, the number after /c/ in an ajio.com category link. The store's sort can place a product with no reduction among them: its price before discount and discount are null. AJIO's seasonal sale pages change with each sale and are not read. An unknown category is refused. When AJIO refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list AJIO deals on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_deals

### Is there a ajio.com API to list AJIO deals?

You do not need one. "List AJIO deals" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_name, total_pages, has_next_page, total_results.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It only reads. It looks things up on ajio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/list_deals
