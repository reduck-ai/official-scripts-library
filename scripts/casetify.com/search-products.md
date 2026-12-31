# Search CASETiFY products

Automatically search CASETiFY products on casetify.com. Search CASETiFY (casetify.com), the shop for phone cases and tech accessories, by free text, one page of up to 48 products at a time, in the site's order. Each product has its name, device, case type, link (Get CASETiFY product takes it), price and struck-through price, picture, and the badges and labels its card shows, such as Limited. A device named in the query ("iphone 17 miffy") narrows the results to that device, as on the site. Optional: the site's sort order, a page number, and filters taken from the filters of an earlier answer. CASETiFY ranks its whole catalogue by likeness to the query, so a query with no real match still returns products. Prices and currency are those of the country the browser is in, which the site chooses from its address: store_country names it, and the site has no picker to change it. promotions gives the announcements of the page, discount codes included. A card shows no rating or delivery line: Get CASETiFY product gives them.

- Site: casetify.com
- Address: `reduck/casetify.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casetify.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casetify.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "miffy" or "iphone 17 clear case".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: handpick (Our Picks, the default), new (New), popular (Popular).
- `filters` (array, optional): Filters of the site, each as id:option, taken from filters of an earlier answer, for example "A_Style:Christmas".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): The filters the site offers for this search.
- `currency` (string | null, optional)
- `promotions` (array, optional): The announcements in the bar at the top of the page, with their discount codes. They are for the whole shop: some products are excluded, which the page of the product says.
- `store_country` (string | null, optional): The country (code) whose prices the site shows, which it takes from the browser's address.

## FAQ

### What does "Search CASETiFY products" do?

Search CASETiFY (casetify.com), the shop for phone cases and tech accessories, by free text, one page of up to 48 products at a time, in the site's order. Each product has its name, device, case type, link (Get CASETiFY product takes it), price and struck-through price, picture, and the badges and labels its card shows, such as Limited. A device named in the query ("iphone 17 miffy") narrows the results to that device, as on the site. Optional: the site's sort order, a page number, and filters taken from the filters of an earlier answer. CASETiFY ranks its whole catalogue by likeness to the query, so a query with no real match still returns products. Prices and currency are those of the country the browser is in, which the site chooses from its address: store_country names it, and the site has no picker to change it. promotions gives the announcements of the page, discount codes included. A card shows no rating or delivery line: Get CASETiFY product gives them.

### How do I automatically search CASETiFY products on casetify.com?

Ask an AI agent connected to Reduck to run reduck/casetify.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/search-products

### Is there a casetify.com API to search CASETiFY products?

You do not need one. "Search CASETiFY products" drives the real casetify.com pages in a browser, so it works whether or not casetify.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, currency, promotions, has_next_page, store_country.

### Do I need to be logged in to casetify.com?

No. It only uses pages of casetify.com that are reachable without signing in.

### Does it change anything on casetify.com, or only read data?

It only reads. It looks things up on casetify.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casetify.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casetify.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casetify.com/search-products
