# List COS deals

Automatically list COS deals on cos.com. List the products that COS (cos.com, the fashion brand) sells now below their regular price, one page of up to 60 at a time. Without tab, it reads the first sale page of the shop's menu (the women's sale); tabs gives every sale page of the menu, for women and men and by category (coats and jackets, knitwear, trousers, accessories...), with the id to pass back as tab. Each deal has its id, name, link, price, regular price, lowest price of the last 30 days, discount, currency, pictures, colours and stock. country picks the store and its currency (the United Kingdom by default). Also takes the shop's sort orders, and filters from refinements. The sale pages change with the season: when the menu has none, tabs and deals are empty. A page past the last one returns an empty list.

- Site: cos.com
- Address: `reduck/cos.com/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cos.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cos.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, for example men/sale/trousers. Omit it for the first sale page of the menu.
- `page` (integer, optional): Page of deals, from 1.
- `sort` (string, optional): Order of the deals, as the shop offers it.
- `limit` (integer, optional): Deals per page.
- `country` (string, optional): Country to deliver to, as a two-letter code (GB, US, DE, FR, NL, BE...). It picks the store, its prices and its currency. Default GB.
- `language` (string, optional): Language of the store, for a country with several: de or en for DE, de, fr or en for CH, en or fr for CA. Default: the main one.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call in the same country, for example color_filter:black.

## Output

- `tab` (string | null, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `country` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)
- `url` (string | null, optional)

## FAQ

### What does "List COS deals" do?

List the products that COS (cos.com, the fashion brand) sells now below their regular price, one page of up to 60 at a time. Without tab, it reads the first sale page of the shop's menu (the women's sale); tabs gives every sale page of the menu, for women and men and by category (coats and jackets, knitwear, trousers, accessories...), with the id to pass back as tab. Each deal has its id, name, link, price, regular price, lowest price of the last 30 days, discount, currency, pictures, colours and stock. country picks the store and its currency (the United Kingdom by default). Also takes the shop's sort orders, and filters from refinements. The sale pages change with the season: when the menu has none, tabs and deals are empty. A page past the last one returns an empty list.

### How do I automatically list COS deals on cos.com?

Ask an AI agent connected to Reduck to run reduck/cos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/list_deals

### Is there a cos.com API to list COS deals?

You do not need one. "List COS deals" drives the real cos.com pages in a browser, so it works whether or not cos.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, country, language, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, total, country, refinements, has_next_page.

### Do I need to be logged in to cos.com?

No. It only uses pages of cos.com that are reachable without signing in.

### Does it change anything on cos.com, or only read data?

It only reads. It looks things up on cos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cos.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cos.com/list_deals
