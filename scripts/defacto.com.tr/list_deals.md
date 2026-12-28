# List DeFacto Türkiye deals

Automatically list DeFacto Türkiye deals on defacto.com.tr. List the reduced products of defacto.com.tr, one page of 24 at a time: by default the outlet's deals page (Fırsatı Yakala), or a deals place by its id from tabs (the outlet's sections for women, men, children and babies, and the seasonal sale pages such as Yılbaşı İndirimleri). Each deal gives its URL and id, name, the price to pay and the price before the discount in TRY, pictures, colour, other colours, sizes and product code. Returns the deals places the site links to now in tabs, the result count and whether a next page exists. Seasonal sale pages change with each sale. Pass page for the next page.

- Site: defacto.com.tr
- Address: `reduck/defacto.com.tr/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/defacto.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs (for example firsati-yakala or yilbasi-indirimleri). Omit for the first place the site links to.
- `page` (integer, optional): The page of deals, 24 each.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `has_next_page` (boolean | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List DeFacto Türkiye deals" do?

List the reduced products of defacto.com.tr, one page of 24 at a time: by default the outlet's deals page (Fırsatı Yakala), or a deals place by its id from tabs (the outlet's sections for women, men, children and babies, and the seasonal sale pages such as Yılbaşı İndirimleri). Each deal gives its URL and id, name, the price to pay and the price before the discount in TRY, pictures, colour, other colours, sizes and product code. Returns the deals places the site links to now in tabs, the result count and whether a next page exists. Seasonal sale pages change with each sale. Pass page for the next page.

### How do I automatically list DeFacto Türkiye deals on defacto.com.tr?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/list_deals

### Is there a defacto.com.tr API to list DeFacto Türkiye deals?

You do not need one. "List DeFacto Türkiye deals" drives the real defacto.com.tr pages in a browser, so it works whether or not defacto.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to defacto.com.tr?

No. It only uses pages of defacto.com.tr that are reachable without signing in.

### Does it change anything on defacto.com.tr, or only read data?

It only reads. It looks things up on defacto.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/defacto.com.tr/list_deals
