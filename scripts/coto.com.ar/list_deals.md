# List Coto deals

Automatically list Coto deals on coto.com.ar. List the products on offer at Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, from the Ofertas pages of its menu, 24 a page. Returns those pages in tabs ("2X1", "Hasta 50% DTO!!", "Miembros Comunidad"…): pass a tab id to read that page only; without it, the script reads Todas las Ofertas. Each deal has its id, link, name, brand, price in Argentine pesos, the regular price before the discount, picture and promotions in the site's words. price is what any shopper pays for one unit: for a multi-buy ("Llevando 2", "2x1") or a Comunidad members offer it stays the regular price, list_price is null, and the lower price is in promotions with its condition. Takes the site's sort orders and filters. Coto counts 10,000 products at most. An empty list means that the page has no offer now.

- Site: coto.com.ar
- Address: `reduck/coto.com.ar/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coto.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs, for example "2x1" or "hasta-50-dto".
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance-descending (Lo más relevante, the default), name A to Z or Z to A, price low to high or high to low (Coto sorts by the regular price).
- `filters` (array, optional): The site's filters, each as id:value from filters of an earlier call, for example "product_brand:ARCOR" or "group_id:catv00001990" (a category). Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters this page offers, with their values and counts.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The offers pages of the site's menu.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Products of the page, 10,000 at most.
- `filters` (array | null, optional): The filters this page offers. Null unless include_filters is set.

## FAQ

### What does "List Coto deals" do?

List the products on offer at Coto (coto.com.ar), the Argentine supermarket that also sells appliances, clothing and homeware, from the Ofertas pages of its menu, 24 a page. Returns those pages in tabs ("2X1", "Hasta 50% DTO!!", "Miembros Comunidad"…): pass a tab id to read that page only; without it, the script reads Todas las Ofertas. Each deal has its id, link, name, brand, price in Argentine pesos, the regular price before the discount, picture and promotions in the site's words. price is what any shopper pays for one unit: for a multi-buy ("Llevando 2", "2x1") or a Comunidad members offer it stays the regular price, list_price is null, and the lower price is in promotions with its condition. Takes the site's sort orders and filters. Coto counts 10,000 products at most. An empty list means that the page has no offer now.

### How do I automatically list Coto deals on coto.com.ar?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/list_deals

### Is there a coto.com.ar API to list Coto deals?

You do not need one. "List Coto deals" drives the real coto.com.ar pages in a browser, so it works whether or not coto.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, has_next_page, total_results.

### Do I need to be logged in to coto.com.ar?

No. It only uses pages of coto.com.ar that are reachable without signing in.

### Does it change anything on coto.com.ar, or only read data?

It only reads. It looks things up on coto.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coto.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coto.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coto.com.ar/list_deals
