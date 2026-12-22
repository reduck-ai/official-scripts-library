# List El Palacio de Hierro deals

Automatically list El Palacio de Hierro deals on elpalaciodehierro.com. List the reduced products of elpalaciodehierro.com (Mexico) from its Ofertas de temporada section, one page (about 52 products) at a time: each deal's id, name, brand, URL, price and price before the discount in Mexican pesos, the promotion label of its card and its picture. Optional: a section of the offers (Pantallas, Mujer, Hogar…) by the id from tabs, the site's sort by price, and its filters (brand, gender, discount range, size, price range…) as name:value from refinements. Returns the sections in tabs, the filters of this view, the total count and the number of pages. When the section has no reduced product, deals is empty.

- Site: elpalaciodehierro.com
- Address: `reduck/elpalaciodehierro.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elpalaciodehierro.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/list_deals
```

## Input

- `tab` (string, optional): A section of the offers, by its id from tabs (for example pantallas-oferta or mujer). Omit for all offers.
- `page` (integer, optional): Result page. pages says how many there are.
- `sort` (string, optional): Sort by price, highest or lowest first. Omit for the site's order.
- `refinements` (array, optional): Filters as name:value, taken from refinements of an earlier call on the same tab, e.g. "brandName:Nike" or "discountPercentage:\"30\"-\"40\"". One value per filter name.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `pages` (integer | null, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List El Palacio de Hierro deals" do?

List the reduced products of elpalaciodehierro.com (Mexico) from its Ofertas de temporada section, one page (about 52 products) at a time: each deal's id, name, brand, URL, price and price before the discount in Mexican pesos, the promotion label of its card and its picture. Optional: a section of the offers (Pantallas, Mujer, Hogar…) by the id from tabs, the site's sort by price, and its filters (brand, gender, discount range, size, price range…) as name:value from refinements. Returns the sections in tabs, the filters of this view, the total count and the number of pages. When the section has no reduced product, deals is empty.

### How do I automatically list El Palacio de Hierro deals on elpalaciodehierro.com?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/list_deals

### Is there a elpalaciodehierro.com API to list El Palacio de Hierro deals?

You do not need one. "List El Palacio de Hierro deals" drives the real elpalaciodehierro.com pages in a browser, so it works whether or not elpalaciodehierro.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, pages, total, currency, refinements, has_next_page.

### Do I need to be logged in to elpalaciodehierro.com?

No. It only uses pages of elpalaciodehierro.com that are reachable without signing in.

### Does it change anything on elpalaciodehierro.com, or only read data?

It only reads. It looks things up on elpalaciodehierro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elpalaciodehierro.com/list_deals
