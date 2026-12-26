# List flaconi.de deals

Automatically list flaconi.de deals on flaconi.de. List the products that the German beauty shop flaconi.de sells below their regular price, from its Sale pages, one page of up to 48 at a time: name, brand, price in euros, recommended retail price and discount, lowest price of the last 30 days, price per unit, link, picture and badges. Optional: a Sale section (perfume, skin care, make-up, hair, outlet, returned goods) by its id from tabs, a sort and a price range. Pass next_cursor back as cursor for the next page; it is null on the last one. Returns the shop's Sale sections in tabs. The products in the ad slots of the page, mostly at their regular price, are apart in sponsored_products. A card shows no rating, stock or delivery: Get flaconi.de product gives them. An empty list means that the section has no reduced product now.

- Site: flaconi.de
- Address: `reduck/flaconi.de/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flaconi.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flaconi.de/list_deals
```

## Input

- `tab` (string, optional): A Sale section, by its id from tabs, for example sale-parfuem. Default: sale, all of them.
- `sort` (string, optional): Sort order: popular (Beliebteste, the default), price_asc, price_desc, newest (Neuheiten).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Maximum price, in euros.
- `minPrice` (number, optional): Minimum price, in euros.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The reduced products of the section.
- `next_cursor` (integer | null, required)
- `sponsored_products` (array, required): The products in the page's ad slots (Gesponsert), with the same fields as deals. Most are at their regular price: see on_sale.
- `total_results` (integer | null, optional)

## FAQ

### What does "List flaconi.de deals" do?

List the products that the German beauty shop flaconi.de sells below their regular price, from its Sale pages, one page of up to 48 at a time: name, brand, price in euros, recommended retail price and discount, lowest price of the last 30 days, price per unit, link, picture and badges. Optional: a Sale section (perfume, skin care, make-up, hair, outlet, returned goods) by its id from tabs, a sort and a price range. Pass next_cursor back as cursor for the next page; it is null on the last one. Returns the shop's Sale sections in tabs. The products in the ad slots of the page, mostly at their regular price, are apart in sponsored_products. A card shows no rating, stock or delivery: Get flaconi.de product gives them. An empty list means that the section has no reduced product now.

### How do I automatically list flaconi.de deals on flaconi.de?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/list_deals

### Is there a flaconi.de API to list flaconi.de deals?

You do not need one. "List flaconi.de deals" drives the real flaconi.de pages in a browser, so it works whether or not flaconi.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results, sponsored_products.

### Do I need to be logged in to flaconi.de?

No. It only uses pages of flaconi.de that are reachable without signing in.

### Does it change anything on flaconi.de, or only read data?

It only reads. It looks things up on flaconi.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flaconi.de/list_deals
