# List Castorama deals

Automatically list Castorama deals on castorama.fr. List the products of a castorama.fr deals listing, one page of about 48 at a time: each product's id, name, link, price and struck-through list price in euros, the badge the card shows (Promotion, Déstockage, Top offre…), rating, review count, seller, the card's delivery line and image. The deals page (Bons plans > Bonnes affaires) has no products of its own: its banners lead to the listings, returned in tabs with their label and an id. Without a tab, the script reads the first banner's listing (today "Top prix maison en fête"); pass an id from tabs as tab to read another (bons plans outillage, offres exclu web, idées cadeaux…). The tabs change with Castorama's operations; an id not among today's tabs is refused with the list. Stop paging when has_next_page is false. Pass a product id to Get Castorama product for its full delivery and stock lines. When Castorama refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: castorama.fr
- Address: `reduck/castorama.fr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/castorama.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/castorama.fr/list_deals
```

## Input

- `tab` (string, optional): A deals listing, by its id from tabs (for example /bonnes-affaires/toutes-les-offres-outillage/cat_id_0010212.cat). Omit for the first banner of the deals page. An id that is not among today's tabs is refused, with the list.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.

## Output

- `tab` (string, required): The id of the listing read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of price and list_price: EUR.
- `has_next_page` (boolean, required)
- `page_size` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Castorama deals" do?

List the products of a castorama.fr deals listing, one page of about 48 at a time: each product's id, name, link, price and struck-through list price in euros, the badge the card shows (Promotion, Déstockage, Top offre…), rating, review count, seller, the card's delivery line and image. The deals page (Bons plans > Bonnes affaires) has no products of its own: its banners lead to the listings, returned in tabs with their label and an id. Without a tab, the script reads the first banner's listing (today "Top prix maison en fête"); pass an id from tabs as tab to read another (bons plans outillage, offres exclu web, idées cadeaux…). The tabs change with Castorama's operations; an id not among today's tabs is refused with the list. Stop paging when has_next_page is false. Pass a product id to Get Castorama product for its full delivery and stock lines. When Castorama refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Castorama deals on castorama.fr?

Ask an AI agent connected to Reduck to run reduck/castorama.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.fr/list_deals

### Is there a castorama.fr API to list Castorama deals?

You do not need one. "List Castorama deals" drives the real castorama.fr pages in a browser, so it works whether or not castorama.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, page_size, has_next_page, total_results.

### Do I need to be logged in to castorama.fr?

No. It only uses pages of castorama.fr that are reachable without signing in.

### Does it change anything on castorama.fr, or only read data?

It only reads. It looks things up on castorama.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/castorama.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/castorama.fr/list_deals
