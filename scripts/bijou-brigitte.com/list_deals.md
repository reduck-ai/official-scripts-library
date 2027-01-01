# List Bijou Brigitte deals

Automatically list Bijou Brigitte deals on bijou-brigitte.com. List the reduced products of Bijou Brigitte's sale page, up to 48 at a time: each product's article number, name, link, pictures, price, price before the discount, currency and labels. tabs gives the deals pages in the shop's menu; pass the id of one as tab to read it alone. Optional: the shop's sort orders, a price range and its filters, whose values filters gives. Pass next_cursor back as cursor for the next page; it is null on the last one. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland. A store with no sale page at the moment returns no tabs and no deals. A product of the sale can be sold out: in_stock says so.

- Site: bijou-brigitte.com
- Address: `reduck/bijou-brigitte.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bijou-brigitte.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the shop's sale page.
- `sort` (string, optional): Sort order: nosto-recommendation (recommended, the default), neueste (newest), price-asc, price-desc, name-asc, name-desc.
- `limit` (integer, optional): Maximum number of products returned, from the 48 of a page.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `country` (string, optional): Country code of the store to use, from the shop's country picker: DE (default), AT, ES, FR, IT, NL or PL. Each store has its own language, prices and delivery.
- `price_max` (number, optional): Maximum price, in the store's currency.
- `price_min` (number, optional): Minimum price, in the store's currency.
- `refinements` (array, optional): Filters as label:option, from filters of an earlier call, for example "Material:925 Silber". Options of one group are alternatives; different groups all apply. One the page does not offer is refused.

## Output

- `tab` (string | null, required): The deals page read. Null when the store has no sale page now.
- `url` (string, required)
- `tabs` (array, required): The deals pages in the shop's menu. Empty when it has none now.
- `deals` (array, required)
- `filters` (array, required): The filters this page offers, before any is applied. A group with options goes in refinements as label:option; the price group gives its bounds.
- `next_cursor` (integer | null, required): Null on the last page.

## FAQ

### What does "List Bijou Brigitte deals" do?

List the reduced products of Bijou Brigitte's sale page, up to 48 at a time: each product's article number, name, link, pictures, price, price before the discount, currency and labels. tabs gives the deals pages in the shop's menu; pass the id of one as tab to read it alone. Optional: the shop's sort orders, a price range and its filters, whose values filters gives. Pass next_cursor back as cursor for the next page; it is null on the last one. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland. A store with no sale page at the moment returns no tabs and no deals. A product of the sale can be sold out: in_stock says so.

### How do I automatically list Bijou Brigitte deals on bijou-brigitte.com?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/list_deals

### Is there a bijou-brigitte.com API to list Bijou Brigitte deals?

You do not need one. "List Bijou Brigitte deals" drives the real bijou-brigitte.com pages in a browser, so it works whether or not bijou-brigitte.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, country, price_max, price_min, refinements.

### What does it return?

It returns tab, url, tabs, deals, filters, next_cursor.

### Do I need to be logged in to bijou-brigitte.com?

No. It only uses pages of bijou-brigitte.com that are reachable without signing in.

### Does it change anything on bijou-brigitte.com, or only read data?

It only reads. It looks things up on bijou-brigitte.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bijou-brigitte.com/list_deals
