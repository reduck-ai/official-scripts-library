# List Besson deals

Automatically list Besson deals on besson-shoes.com. List the reduced products of Besson (besson-shoes.com), one page at a time: each deal's reference, name, brand, picture, price, price before the discount, rating, colours and sizes. During a members' sale the reduction is member_price, kept for members of the loyalty programme under the condition in member_offer: price is then what everyone else pays, and list_price is null. tabs lists the sale sections of the shop's menu, then its main categories, which are read with the shop's own discount filter; pass one id back as tab. Without tab, the shop's first sale section is read, or its first category when no sale is on. deals is empty when the shop offers no discount there. country chooses the store of a country Besson delivers to; sales differ between stores.

- Site: besson-shoes.com
- Address: `reduck/besson-shoes.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/besson-shoes.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/list_deals
```

## Input

- `tab` (string, optional): A section, by its id from tabs. They change with each sale, except the main categories (femme, homme and enfant in France).
- `page` (integer, optional): Page of the section, up to 39 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: position, the shop's own order.
- `country` (string, optional): The country to deliver to, as a code: FR (default), MC, BE, ES, DE, IT, LU, NL or PT.
- `filters` (array, optional): Filters as group:value, taken from filters of an earlier call for the same section.
- `direction` (string, optional): Direction of the sort.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `message` (string | null, optional): What the page says when it has no product to show.
- `member_offer` (string | null, optional): The condition of the member prices, as the page writes it.

## FAQ

### What does "List Besson deals" do?

List the reduced products of Besson (besson-shoes.com), one page at a time: each deal's reference, name, brand, picture, price, price before the discount, rating, colours and sizes. During a members' sale the reduction is member_price, kept for members of the loyalty programme under the condition in member_offer: price is then what everyone else pays, and list_price is null. tabs lists the sale sections of the shop's menu, then its main categories, which are read with the shop's own discount filter; pass one id back as tab. Without tab, the shop's first sale section is read, or its first category when no sale is on. deals is empty when the shop offers no discount there. country chooses the store of a country Besson delivers to; sales differ between stores.

### How do I automatically list Besson deals on besson-shoes.com?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/list_deals

### Is there a besson-shoes.com API to list Besson deals?

You do not need one. "List Besson deals" drives the real besson-shoes.com pages in a browser, so it works whether or not besson-shoes.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, country, filters, direction.

### What does it return?

It returns tab, url, page, tabs, deals, filters, message, member_offer, has_next_page.

### Do I need to be logged in to besson-shoes.com?

No. It only uses pages of besson-shoes.com that are reachable without signing in.

### Does it change anything on besson-shoes.com, or only read data?

It only reads. It looks things up on besson-shoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/besson-shoes.com/list_deals
