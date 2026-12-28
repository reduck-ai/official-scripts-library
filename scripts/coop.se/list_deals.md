# List Coop.se deals

Automatically list Coop.se deals on coop.se. List the current offers of the Coop online grocery store (coop.se), from its Aktuella erbjudanden page, 48 products a page, with its brand filter. Each deal has its EAN id, name, brand, package size, URL, price in SEK, the ordinary price, the offer (its label as the card writes it, such as "2 för 59 kr", the number to buy, the price for that number, whether it is for members only, and its end date), comparative price, labels, category and picture. For a members-only offer (Medlemspris), price is the ordinary price and the offer holds the members' price. total is the number of products on offer; tabs lists the deals pages the script reads.

- Site: coop.se
- Address: `reduck/coop.se/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.se/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.se/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: aktuella-erbjudanden, the only one.
- `page` (integer, optional): Result page, 48 products a page. has_next_page says when to stop.
- `brands` (array, optional): Brands to keep, as the Varumärke filter names them (values from filters.brands).

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `filters` (object, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "List Coop.se deals" do?

List the current offers of the Coop online grocery store (coop.se), from its Aktuella erbjudanden page, 48 products a page, with its brand filter. Each deal has its EAN id, name, brand, package size, URL, price in SEK, the ordinary price, the offer (its label as the card writes it, such as "2 för 59 kr", the number to buy, the price for that number, whether it is for members only, and its end date), comparative price, labels, category and picture. For a members-only offer (Medlemspris), price is the ordinary price and the offer holds the members' price. total is the number of products on offer; tabs lists the deals pages the script reads.

### How do I automatically list Coop.se deals on coop.se?

Ask an AI agent connected to Reduck to run reduck/coop.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/list_deals

### Is there a coop.se API to list Coop.se deals?

You do not need one. "List Coop.se deals" drives the real coop.se pages in a browser, so it works whether or not coop.se offers an API for this.

### What information do I need to provide?

Optional: tab, page, brands.

### What does it return?

It returns tab, url, page, tabs, deals, total, filters, ships_to, has_next_page.

### Do I need to be logged in to coop.se?

No. It only uses pages of coop.se that are reachable without signing in.

### Does it change anything on coop.se, or only read data?

It only reads. It looks things up on coop.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.se/list_deals
