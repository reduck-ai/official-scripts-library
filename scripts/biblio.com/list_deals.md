# List Biblio discount books

Automatically list Biblio discount books on biblio.com. List the books on sale on Biblio (its Specials and Discount Books), one page of 20 listings at a time, each with its sale price, the struck-through price before the discount and the saving, shipping price to the country Biblio detects from the browser's address, condition, binding, seller and picture. Some listings in Biblio's discount filter show no struck-through price: list_price is then null. tabs gives the places of deals found on the site; pass a tab's id back as tab. Prices are in the currency the site shows (US dollars by default). An empty deals list means Biblio shows no discounted copy there today.

- Site: biblio.com
- Address: `reduck/biblio.com/list_deals`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biblio.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biblio.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, from tabs: discount-books is Biblio's Discount books filter (Specials and Discount Books).
- `page` (integer, optional): Result page, 20 listings a page.
- `query` (string, optional): Optional keywords to keep to discounted copies of matching books.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string | null, optional)

## FAQ

### What does "List Biblio discount books" do?

List the books on sale on Biblio (its Specials and Discount Books), one page of 20 listings at a time, each with its sale price, the struck-through price before the discount and the saving, shipping price to the country Biblio detects from the browser's address, condition, binding, seller and picture. Some listings in Biblio's discount filter show no struck-through price: list_price is then null. tabs gives the places of deals found on the site; pass a tab's id back as tab. Prices are in the currency the site shows (US dollars by default). An empty deals list means Biblio shows no discounted copy there today.

### How do I automatically list Biblio discount books on biblio.com?

Ask an AI agent connected to Reduck to run reduck/biblio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/list_deals

### Is there a biblio.com API to list Biblio discount books?

You do not need one. "List Biblio discount books" drives the real biblio.com pages in a browser, so it works whether or not biblio.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, query.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to biblio.com?

No. It only uses pages of biblio.com that are reachable without signing in.

### Does it change anything on biblio.com, or only read data?

It only reads. It looks things up on biblio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biblio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biblio.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biblio.com/list_deals
