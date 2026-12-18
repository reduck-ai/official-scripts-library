# List Verizon deals

Automatically list Verizon deals on verizon.com. List the device and accessory deals on Verizon's deals page (verizon.com/deals): each product's id, type (device or accessory), brand, title, URL, picture, categories and the deal as Verizon writes it ("Save $220.", "Trade in and save up to $500."). Accessories come with their price and the price before the deal; phones, tablets and watches with the monthly price, its term in months and Verizon's label ("Starts at $13.33/mo for 36 months, 0% APR"). The page's campaign tiles (bundles such as "phone + watch on us") come apart in promotions. Optional: a tab (Smartphones, Tablets, Smartwatches, Accessories & more) and a brand, by the ids from tabs and brands, as the page's own tabs and brand buttons filter; a tab or brand the page does not offer is refused with the ones it does. The page shows every deal at once (no paging), and its offers change with Verizon's events. Prices are in US dollars for a signed-out visitor.

- Site: verizon.com
- Address: `reduck/verizon.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs (e.g. "Smartphones", "Accessories & more"); "all" or omitted for All devices.
- `brands` (array, optional): Brand buttons of the tab to press, by their ids from brand_filters (e.g. ["Samsung"]). Several add up, as on the page. Omit for every brand.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The page's tabs; pass an id back as tab.
- `deals` (array, required)
- `brands` (array, required)
- `promotions` (array, required)
- `brand_filters` (array, required): The brand buttons the page shows on this tab; pass ids back in brands.

## FAQ

### What does "List Verizon deals" do?

List the device and accessory deals on Verizon's deals page (verizon.com/deals): each product's id, type (device or accessory), brand, title, URL, picture, categories and the deal as Verizon writes it ("Save $220.", "Trade in and save up to $500."). Accessories come with their price and the price before the deal; phones, tablets and watches with the monthly price, its term in months and Verizon's label ("Starts at $13.33/mo for 36 months, 0% APR"). The page's campaign tiles (bundles such as "phone + watch on us") come apart in promotions. Optional: a tab (Smartphones, Tablets, Smartwatches, Accessories & more) and a brand, by the ids from tabs and brands, as the page's own tabs and brand buttons filter; a tab or brand the page does not offer is refused with the ones it does. The page shows every deal at once (no paging), and its offers change with Verizon's events. Prices are in US dollars for a signed-out visitor.

### How do I automatically list Verizon deals on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_deals

### Is there a verizon.com API to list Verizon deals?

You do not need one. "List Verizon deals" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Optional: tab, brands.

### What does it return?

It returns tab, url, tabs, deals, brands, promotions, brand_filters.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It only reads. It looks things up on verizon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/list_deals
