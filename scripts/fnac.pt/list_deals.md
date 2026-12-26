# List Fnac Portugal deals

Automatically list Fnac Portugal deals on fnac.pt. List the products of a deals page of Fnac Portugal (fnac.pt), in the site's order. The default is Oportunidades FNAC, the deals page of the site's header; tabs lists the deals pages it links to (for example gaming, music, toys, computers, TV, Fnac Outlet) and those linked beside the page read. tab reads one of them by its id: take it from tabs, as any other page of the site is read as it is. A department page shows its products in sections, all in one answer; a narrower page is a list of 20 products a page: pass next_cursor back as cursor for the next one, null on the last page. Each deal has its id and link (Get Fnac Portugal product takes the id), title, picture, price and price before the discount in euros, discount, badges, rating, review count, brand and seller. Fnac also puts products with no struck-through price on these pages: their list_price is null. An id that Fnac does not know is refused. Texts are in Portuguese.

- Site: fnac.pt
- Address: `reduck/fnac.pt/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.pt/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example s1420634. Omit for Oportunidades FNAC.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The products of the page, in the site's order, each one once.
- `title` (string | null, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): Number of products of a list, as Fnac states it. Null on a department page.

## FAQ

### What does "List Fnac Portugal deals" do?

List the products of a deals page of Fnac Portugal (fnac.pt), in the site's order. The default is Oportunidades FNAC, the deals page of the site's header; tabs lists the deals pages it links to (for example gaming, music, toys, computers, TV, Fnac Outlet) and those linked beside the page read. tab reads one of them by its id: take it from tabs, as any other page of the site is read as it is. A department page shows its products in sections, all in one answer; a narrower page is a list of 20 products a page: pass next_cursor back as cursor for the next one, null on the last page. Each deal has its id and link (Get Fnac Portugal product takes the id), title, picture, price and price before the discount in euros, discount, badges, rating, review count, brand and seller. Fnac also puts products with no struck-through price on these pages: their list_price is null. An id that Fnac does not know is refused. Texts are in Portuguese.

### How do I automatically list Fnac Portugal deals on fnac.pt?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/list_deals

### Is there a fnac.pt API to list Fnac Portugal deals?

You do not need one. "List Fnac Portugal deals" drives the real fnac.pt pages in a browser, so it works whether or not fnac.pt offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to fnac.pt?

No. It only uses pages of fnac.pt that are reachable without signing in.

### Does it change anything on fnac.pt, or only read data?

It only reads. It looks things up on fnac.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.pt/list_deals
