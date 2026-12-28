# List Día Spain deals

Automatically list Día Spain deals on dia.es. List the products on offer in the online supermarket of Día in Spain (dia.es), from its Ofertas page. Without tab, it returns the page as it opens: the first offers of two categories at a time. With tab, a category id from tabs, it returns all the offers of that category, about 24 a page. Each deal has its id, URL, name, brand, price in euros, the price before the discount and the discount percent when the price is reduced, price per kilo, litre or unit, picture, promotions, badges, category and whether it is in stock. Offers on a second unit (for example "2ª UD 50% DTO.") do not lower the price of one unit: their list_price is null. A price with club_price true is for members of Día's free loyalty club. Pass next_cursor back as cursor for the next page; it is null on the last one. Optional: a Spanish postcode, as the offers depend on it. A category with no offer returns an empty list, an unknown tab fails with cause "invalid_tab", and a postcode that Día does not deliver to with cause "place_not_served". Texts are in Spanish.

- Site: dia.es
- Address: `reduck/dia.es/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dia.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dia.es/list_deals
```

## Input

- `tab` (string, optional): A category of offers, by its id from tabs, for example L118 (Cervezas, vinos y licores). Omit for the page's default view.
- `cursor` (string, optional): next_cursor of the previous call, with the same tab.
- `zipCode` (string, optional): Spanish postcode to deliver to, for example 08001. Without it, the store's default place (Madrid).

## Output

- `url` (string, required)
- `tabs` (array, required): The categories of the store. One with no offer now gives an empty list.
- `deals` (array, required)
- `next_cursor` (string | null, required)
- `tab` (string | null, optional)
- `total_deals` (integer | null, optional): The count the site gives, for the tab or for all categories.

## FAQ

### What does "List Día Spain deals" do?

List the products on offer in the online supermarket of Día in Spain (dia.es), from its Ofertas page. Without tab, it returns the page as it opens: the first offers of two categories at a time. With tab, a category id from tabs, it returns all the offers of that category, about 24 a page. Each deal has its id, URL, name, brand, price in euros, the price before the discount and the discount percent when the price is reduced, price per kilo, litre or unit, picture, promotions, badges, category and whether it is in stock. Offers on a second unit (for example "2ª UD 50% DTO.") do not lower the price of one unit: their list_price is null. A price with club_price true is for members of Día's free loyalty club. Pass next_cursor back as cursor for the next page; it is null on the last one. Optional: a Spanish postcode, as the offers depend on it. A category with no offer returns an empty list, an unknown tab fails with cause "invalid_tab", and a postcode that Día does not deliver to with cause "place_not_served". Texts are in Spanish.

### How do I automatically list Día Spain deals on dia.es?

Ask an AI agent connected to Reduck to run reduck/dia.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/list_deals

### Is there a dia.es API to list Día Spain deals?

You do not need one. "List Día Spain deals" drives the real dia.es pages in a browser, so it works whether or not dia.es offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_deals.

### Do I need to be logged in to dia.es?

No. It only uses pages of dia.es that are reachable without signing in.

### Does it change anything on dia.es, or only read data?

It only reads. It looks things up on dia.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dia.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dia.es/list_deals
