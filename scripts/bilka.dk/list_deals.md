# List Bilka deals

Automatically list Bilka deals on bilka.dk. List the products on offer at bilka.dk (Denmark), one page of about 60 at a time, from the shop's own offer pages: Restsalg (clearance), offers by department (electronics, home, garden, toys, clothes, wine…), by price range and by brand (Apple, Samsung, LEGO…). tabs lists these pages, each with its name and an id: pass an id back as tab to read that page. Without tab, the shop's general offers page is read, or the first offer page of its menu when the general page is closed. Each deal has its product id, name, link, price in Danish kroner, the price before the discount (Før), badges such as "Spar 50%" or "Restsalg", offer dates, picture, brand and the online and pickup stock lines. A product marked Skarp pris shows no earlier price: its list_price is then null. A page with no offer today returns deals empty. Pass next_cursor back as cursor for the next page; it is null on the last one. A tab that the shop does not have is refused.

- Site: bilka.dk
- Address: `reduck/bilka.dk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bilka.dk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bilka.dk/list_deals
```

## Input

- `tab` (string, optional): An offer page, by its id from tabs, for example /tilbud-kampagner/tilbud/tilbud-paa-elektronik/pl/tilbud-elektronik/. Omit for the general offers.
- `sort` (string, optional): best_match (bedste match, the site's default), price_asc (laveste pris) or price_desc (højeste pris).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List Bilka deals" do?

List the products on offer at bilka.dk (Denmark), one page of about 60 at a time, from the shop's own offer pages: Restsalg (clearance), offers by department (electronics, home, garden, toys, clothes, wine…), by price range and by brand (Apple, Samsung, LEGO…). tabs lists these pages, each with its name and an id: pass an id back as tab to read that page. Without tab, the shop's general offers page is read, or the first offer page of its menu when the general page is closed. Each deal has its product id, name, link, price in Danish kroner, the price before the discount (Før), badges such as "Spar 50%" or "Restsalg", offer dates, picture, brand and the online and pickup stock lines. A product marked Skarp pris shows no earlier price: its list_price is then null. A page with no offer today returns deals empty. Pass next_cursor back as cursor for the next page; it is null on the last one. A tab that the shop does not have is refused.

### How do I automatically list Bilka deals on bilka.dk?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/list_deals

### Is there a bilka.dk API to list Bilka deals?

You do not need one. "List Bilka deals" drives the real bilka.dk pages in a browser, so it works whether or not bilka.dk offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to bilka.dk?

No. It only uses pages of bilka.dk that are reachable without signing in.

### Does it change anything on bilka.dk, or only read data?

It only reads. It looks things up on bilka.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bilka.dk/list_deals
