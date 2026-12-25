# List Auchan Portugal deals

Automatically list Auchan Portugal deals on auchan.pt. List the products on promotion at Auchan Portugal (auchan.pt), one page at a time, in the order the site gives. Without a tab, it reads the shop's lasting promotions section, Promoções Clube Auchan. tabs lists the sections of the Campanhas page of the day (for example the outlet, groceries or technology), each with its id, name and dates: pass an id as tab to read that section. Each deal has its product id (to pass to Get an Auchan Portugal product), name, brand, link, picture, price in euros, the price before the discount and the discount badge when the card shows them, bottle deposit, price per unit, promotions (for example "-15% NO CARRINHO", a discount given in the cart), rating and review count. A deal given only as a cart discount or a coupon has no price before the discount. Pass a Portuguese postcode as zipCode for the deals of the store that delivers there; ships_to then names that store. A section with no product now, and a page past the last one, return an empty list.

- Site: auchan.pt
- Address: `reduck/auchan.pt/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auchan.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auchan.pt/list_deals
```

## Input

- `tab` (string, optional): A section, by its id from tabs (for example /pt/campanhas/outlet/). Omit for Promoções Clube Auchan.
- `page` (integer, optional): Page of deals, from 1. has_next_page says when to stop.
- `sort` (string, optional): The site's sort order. Omit for the order of the section.
- `limit` (integer, optional): Deals per page. Keep it the same from one page to the next.
- `zipCode` (string, optional): A Portuguese postcode of 7 digits, such as 4000-322, for home delivery. The deals are then those of the store that delivers there.

## Output

- `tab` (string, required): The id of the section read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sections of the Campanhas page. They change with the campaigns.
- `deals` (array, required)
- `title` (string | null, required): The heading of the section. Null when it has no product.
- `ships_to` (string | null, required): The place the header names once a postcode is set. Null without a postcode.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows; 0 when the section has no product, null on a page past the last one.

## FAQ

### What does "List Auchan Portugal deals" do?

List the products on promotion at Auchan Portugal (auchan.pt), one page at a time, in the order the site gives. Without a tab, it reads the shop's lasting promotions section, Promoções Clube Auchan. tabs lists the sections of the Campanhas page of the day (for example the outlet, groceries or technology), each with its id, name and dates: pass an id as tab to read that section. Each deal has its product id (to pass to Get an Auchan Portugal product), name, brand, link, picture, price in euros, the price before the discount and the discount badge when the card shows them, bottle deposit, price per unit, promotions (for example "-15% NO CARRINHO", a discount given in the cart), rating and review count. A deal given only as a cart discount or a coupon has no price before the discount. Pass a Portuguese postcode as zipCode for the deals of the store that delivers there; ships_to then names that store. A section with no product now, and a page past the last one, return an empty list.

### How do I automatically list Auchan Portugal deals on auchan.pt?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/list_deals

### Is there a auchan.pt API to list Auchan Portugal deals?

You do not need one. "List Auchan Portugal deals" drives the real auchan.pt pages in a browser, so it works whether or not auchan.pt offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, zipCode.

### What does it return?

It returns tab, url, page, tabs, deals, title, ships_to, has_next_page, total_results.

### Do I need to be logged in to auchan.pt?

No. It only uses pages of auchan.pt that are reachable without signing in.

### Does it change anything on auchan.pt, or only read data?

It only reads. It looks things up on auchan.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auchan.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auchan.pt/list_deals
