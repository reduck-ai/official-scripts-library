# List Byggmax Sweden deals

Automatically list Byggmax Sweden deals on byggmax.se. List the products byggmax.se, the Swedish building materials and DIY store, has on campaign now, 36 a page, in the site's order. The default place is every product on campaign (På kampanj). tabs lists the campaigns of the shop's campaign page (Kampanjer), such as clearance floors or a brand's offer: pass an id back as tab to read that one only. Each deal has its article number, link, name, brand, price and earlier price in SEK, discount, last day of the offer, badges, picture, stock line when it is out of stock, rating on 5 and review count. For floors and other goods sold by measure, both prices are per price_unit (for example m2). The site also counts as campaigns products with a lower price for several only (badge Pallpris, or 3 for 2): their card shows no earlier price, so list_price is null. total is the number of products the site counts in the place. zipCode picks the Byggmax store of that place, whose range and prices are then shown and which ships_to names. A tab that is not online, or whose page lists no products, is refused. A page past the last one returns an empty list. Texts are in Swedish.

- Site: byggmax.se
- Address: `reduck/byggmax.se/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/byggmax.se/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/byggmax.se/list_deals
```

## Input

- `tab` (string, optional): The id of a campaign, from tabs. Without it, all products on campaign.
- `page` (integer, optional): Page of the place, 36 products each on the site. has_next_page says when to stop.
- `limit` (integer, optional): Maximum number of deals to return from the page.
- `zipCode` (string, optional): A Swedish postcode, for example 11432: the site then shows the range and prices of the Byggmax store of that place.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `ships_to` (string | null, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Byggmax Sweden deals" do?

List the products byggmax.se, the Swedish building materials and DIY store, has on campaign now, 36 a page, in the site's order. The default place is every product on campaign (På kampanj). tabs lists the campaigns of the shop's campaign page (Kampanjer), such as clearance floors or a brand's offer: pass an id back as tab to read that one only. Each deal has its article number, link, name, brand, price and earlier price in SEK, discount, last day of the offer, badges, picture, stock line when it is out of stock, rating on 5 and review count. For floors and other goods sold by measure, both prices are per price_unit (for example m2). The site also counts as campaigns products with a lower price for several only (badge Pallpris, or 3 for 2): their card shows no earlier price, so list_price is null. total is the number of products the site counts in the place. zipCode picks the Byggmax store of that place, whose range and prices are then shown and which ships_to names. A tab that is not online, or whose page lists no products, is refused. A page past the last one returns an empty list. Texts are in Swedish.

### How do I automatically list Byggmax Sweden deals on byggmax.se?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/list_deals

### Is there a byggmax.se API to list Byggmax Sweden deals?

You do not need one. "List Byggmax Sweden deals" drives the real byggmax.se pages in a browser, so it works whether or not byggmax.se offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit, zipCode.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, ships_to, page_count, has_next_page.

### Do I need to be logged in to byggmax.se?

No. It only uses pages of byggmax.se that are reachable without signing in.

### Does it change anything on byggmax.se, or only read data?

It only reads. It looks things up on byggmax.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/byggmax.se/list_deals
