# List Aritzia deals

Automatically list Aritzia deals on aritzia.com. List the products in the Sale section of Aritzia (aritzia.com), 24 at a time: id, name, url, price, list price, currency, pictures, badge, rating, and each colour with its own price and sizes. A product's price is the lowest of its colours. The sale is split into sections (dresses, coats, sweaters): tabs lists them, each with the id to pass back as tab, and without tab the script reads the dresses. country picks the store: Canada (CA, the default, in English or French) or the United States (US). Pass next_cursor back as cursor for the next page; it is null on the last one. deals is empty when the section holds no product.

- Site: aritzia.com
- Address: `reduck/aritzia.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aritzia.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aritzia.com/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs. Omit for the whole sale.
- `sort` (string, optional): Sort order of the site.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `country` (string, optional): The store to browse, by its country: CA (prices in CAD) or US (prices in USD).
- `language` (string, optional): Language of the store. French exists for CA only.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call, for example "price.discount:40-50".

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Aritzia deals" do?

List the products in the Sale section of Aritzia (aritzia.com), 24 at a time: id, name, url, price, list price, currency, pictures, badge, rating, and each colour with its own price and sizes. A product's price is the lowest of its colours. The sale is split into sections (dresses, coats, sweaters): tabs lists them, each with the id to pass back as tab, and without tab the script reads the dresses. country picks the store: Canada (CA, the default, in English or French) or the United States (US). Pass next_cursor back as cursor for the next page; it is null on the last one. deals is empty when the section holds no product.

### How do I automatically list Aritzia deals on aritzia.com?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/list_deals

### Is there a aritzia.com API to list Aritzia deals?

You do not need one. "List Aritzia deals" drives the real aritzia.com pages in a browser, so it works whether or not aritzia.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country, language, refinements.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor, refinements.

### Do I need to be logged in to aritzia.com?

No. It only uses pages of aritzia.com that are reachable without signing in.

### Does it change anything on aritzia.com, or only read data?

It only reads. It looks things up on aritzia.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aritzia.com/list_deals
