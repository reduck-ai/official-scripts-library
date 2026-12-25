# List Farmacity deals

Automatically list Farmacity deals on farmacity.com. List the products on offer at Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, 24 a page, largest discount first unless another sort is given. Without tab it reads the deals page that the site's menu links to now (for example "Especial 2x1"), or the whole store in the site's discount order when no sale is on. tabs lists the deals pages, with the id to pass back as tab; the tab "descuento" is the whole store in discount order, and always exists. Each deal has its id, link, name, brand, price in Argentine pesos, the struck-through price before the discount, promotions in the site's words, badges and pictures. price is what one unit costs: for a multi-buy ("2x1", "3x2") it stays the regular price, list_price is null, and the promotion gives the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme. In discount order, reduced products come first and the products with a multi-buy or no discount come last. Takes the site's sort orders and filters. The cards show no rating or delivery: those fields are null, and Get Farmacity product gives them. A tab that the site no longer has fails with the list of its pages.

- Site: farmacity.com
- Address: `reduck/farmacity.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmacity.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmacity.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example "descuento". Omit it for the first one.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: discount (Descuento, largest first), best_selling (Ventas), relevance (Relevancia), newest (Fecha de release), price or name.
- `limit` (integer, optional): Products per page.
- `filters` (array, optional): The site's filters, each as id:value from filters of an earlier call, for example "brand:dove" or "category-1:maquillaje". Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters this page offers, with their values and counts.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the site's menu, then the whole store in discount order.
- `deals` (array, required)
- `filters` (array | null, required): Null unless include_filters is set.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Farmacity deals" do?

List the products on offer at Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, 24 a page, largest discount first unless another sort is given. Without tab it reads the deals page that the site's menu links to now (for example "Especial 2x1"), or the whole store in the site's discount order when no sale is on. tabs lists the deals pages, with the id to pass back as tab; the tab "descuento" is the whole store in discount order, and always exists. Each deal has its id, link, name, brand, price in Argentine pesos, the struck-through price before the discount, promotions in the site's words, badges and pictures. price is what one unit costs: for a multi-buy ("2x1", "3x2") it stays the regular price, list_price is null, and the promotion gives the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme. In discount order, reduced products come first and the products with a multi-buy or no discount come last. Takes the site's sort orders and filters. The cards show no rating or delivery: those fields are null, and Get Farmacity product gives them. A tab that the site no longer has fails with the list of its pages.

### How do I automatically list Farmacity deals on farmacity.com?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/list_deals

### Is there a farmacity.com API to list Farmacity deals?

You do not need one. "List Farmacity deals" drives the real farmacity.com pages in a browser, so it works whether or not farmacity.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, include_filters.

### What does it return?

It returns tab, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to farmacity.com?

No. It only uses pages of farmacity.com that are reachable without signing in.

### Does it change anything on farmacity.com, or only read data?

It only reads. It looks things up on farmacity.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmacity.com/list_deals
