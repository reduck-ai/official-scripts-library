# List Breuninger deals

Automatically list Breuninger deals on breuninger.com. List the products that Breuninger Germany (breuninger.com) sells below their earlier price, on its Sale pages, one page of about 96 at a time, in the order the site shows them. Each deal gives its product id and link (both taken by Get Breuninger product), name, brand, color, price in euros, the price before the discount, every price line of the card in the site's words (best price, original price), discount label, picture, available sizes and the other colors. When a product has several prices, price is the lowest one and price_text says so ("ab 59,99 €"). tabs lists the Sale pages: women (the default), men, kids and home, and the categories linked from the page that was read, such as clothing or shoes; pass an id back as tab to read that page. Optional: a sort order, a price range in euros and the filters of the page as key=value, for example marke=boss; set include_refinements to get the ones it offers. Pass next_cursor back as cursor for the next page; it is null on the last page. A page past the last one, or a price range with no product, returns an empty list. An unknown tab, an unknown filter and filters that match nothing are refused with a message that says so.

- Site: breuninger.com
- Address: `reduck/breuninger.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breuninger.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breuninger.com/list_deals
```

## Input

- `tab` (string, optional): A Sale page, by its id from tabs: damen/sale (women, the default), herren/sale (men), kinder/sale (kids), home-living/sale (home), or a category such as damen/sale/schuhe.
- `sort` (string, optional): Sort order: popular (the site's default), newest, price_asc (lowest price first), price_desc (highest price first).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (integer, optional): Maximum price, in euros.
- `minPrice` (integer, optional): Minimum price, in euros.
- `refinements` (array, optional): Filters of the page as key=value, for example marke=boss, groesse=38 or farbe=schwarz. Values of one key are alternatives; different keys all apply.
- `include_refinements` (boolean, optional): Also return the filters that the page offers, with their values.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): The number of products of the page and its filters, as the site counts them.
- `headline` (string | null, required): The title of the Sale page, as the site writes it.
- `next_cursor` (integer | null, required)
- `refinements` (array | null, required): The filters of the page. Null unless include_refinements is set.

## FAQ

### What does "List Breuninger deals" do?

List the products that Breuninger Germany (breuninger.com) sells below their earlier price, on its Sale pages, one page of about 96 at a time, in the order the site shows them. Each deal gives its product id and link (both taken by Get Breuninger product), name, brand, color, price in euros, the price before the discount, every price line of the card in the site's words (best price, original price), discount label, picture, available sizes and the other colors. When a product has several prices, price is the lowest one and price_text says so ("ab 59,99 €"). tabs lists the Sale pages: women (the default), men, kids and home, and the categories linked from the page that was read, such as clothing or shoes; pass an id back as tab to read that page. Optional: a sort order, a price range in euros and the filters of the page as key=value, for example marke=boss; set include_refinements to get the ones it offers. Pass next_cursor back as cursor for the next page; it is null on the last page. A page past the last one, or a price range with no product, returns an empty list. An unknown tab, an unknown filter and filters that match nothing are refused with a message that says so.

### How do I automatically list Breuninger deals on breuninger.com?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/list_deals

### Is there a breuninger.com API to list Breuninger deals?

You do not need one. "List Breuninger deals" drives the real breuninger.com pages in a browser, so it works whether or not breuninger.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, refinements, include_refinements.

### What does it return?

It returns tab, url, tabs, deals, total, headline, next_cursor, refinements.

### Do I need to be logged in to breuninger.com?

No. It only uses pages of breuninger.com that are reachable without signing in.

### Does it change anything on breuninger.com, or only read data?

It only reads. It looks things up on breuninger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breuninger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breuninger.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breuninger.com/list_deals
