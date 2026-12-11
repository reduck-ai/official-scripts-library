# List JouéClub deals

Automatically list JouéClub deals on joueclub.fr. Lists the products of the JouéClub (joueclub.fr) promotions page, or of one of its offer pages (a brand offer, Les Jours JouéClub), one page of up to 60 at a time: for each product its link, product id (the EAN of its link), JouéClub reference, title, brand, picture, price and price before the discount in EUR with the discount badge (for example -30%) and the deal label (for example 30% de remise), rating, review count and availability. Returns the offer pages that the list shows, in tabs: pass an id from tabs as tab to read that page. Pass next_cursor back as cursor for the next page; it is null on the last page. A product of an offer page without a discount has list_price null.

- Site: joueclub.fr
- Address: `reduck/joueclub.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joueclub.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/list_deals
```

## Input

- `tab` (string, optional): The offer page to read, by its id from tabs (for example offre-lego-noel, les-jours-joueclub). The default is the promotions page, nos-offres-en-cours.
- `cursor` (string, optional): next_cursor of the previous call, for the next page of the list. Omit for the first page.

## Output

- `tab` (string, required): The id of the offer page read.
- `url` (string, required)
- `page` (integer, required): The page of the list read, from 1.
- `tabs` (array, required): The promotions page and the offer pages that the list shows as cards.
- `deals` (array, required): The products of this page of the list, in its order.
- `total` (integer | null, required): The count the page gives for its whole list, all pages.
- `page_count` (integer, required)
- `next_cursor` (string | null, required): Pass it back as cursor for the next page. Null on the last page.
- `page_title` (string | null, optional)

## FAQ

### What does "List JouéClub deals" do?

Lists the products of the JouéClub (joueclub.fr) promotions page, or of one of its offer pages (a brand offer, Les Jours JouéClub), one page of up to 60 at a time: for each product its link, product id (the EAN of its link), JouéClub reference, title, brand, picture, price and price before the discount in EUR with the discount badge (for example -30%) and the deal label (for example 30% de remise), rating, review count and availability. Returns the offer pages that the list shows, in tabs: pass an id from tabs as tab to read that page. Pass next_cursor back as cursor for the next page; it is null on the last page. A product of an offer page without a discount has list_price null.

### How do I automatically list JouéClub deals on joueclub.fr?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/list_deals

### Is there a joueclub.fr API to list JouéClub deals?

You do not need one. "List JouéClub deals" drives the real joueclub.fr pages in a browser, so it works whether or not joueclub.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, total, page_count, page_title, next_cursor.

### Do I need to be logged in to joueclub.fr?

No. It only uses pages of joueclub.fr that are reachable without signing in.

### Does it change anything on joueclub.fr, or only read data?

It only reads. It looks things up on joueclub.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joueclub.fr/list_deals
