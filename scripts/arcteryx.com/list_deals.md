# List Arc'teryx deals

Automatically list Arc'teryx deals on arcteryx.com. List the products on the sale pages of the Arc'teryx store (arcteryx.com), one page at a time: each with its price, the price before the discount, currency, picture, rating, review count, badges and colours. tabs gives the sale pages the site's menu has now, such as women's and men's; pass one of their ids as tab to read it, without it the first one is read. When the store has no sale, tabs and deals are empty. The price of a product is the lowest of its colours. Pass next_cursor back as cursor until it is null. country sets the shipping region, among those with a store on arcteryx.com; Canada by default.

- Site: arcteryx.com
- Address: `reduck/arcteryx.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcteryx.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/list_deals
```

## Input

- `tab` (string, optional): A sale page to read, by its id from tabs, for example mens/sale. Default: the first one.
- `limit` (integer, optional): Number of products to return, 100 at most.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): The country to ship to, as a code, which sets the store: AT, BE, CA, CH, CZ, DE, DK, ES, FI, FR, GB, IE, IT, NL, NO, PL, SE or US.
- `language` (string, optional): Language of the names and texts.
- `refinements` (array, optional): Filters as group:value, for example categories:Shell Jackets, taken from refinements of an earlier call. Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string | null, required): The sale page read. Null when the store has no sale.
- `url` (string, required): The page read: the sale page, or the home page when the store has no sale.
- `tabs` (array, required): The sale pages of the store's menu. Empty when it has no sale.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `total_results` (integer, required)

## FAQ

### What does "List Arc'teryx deals" do?

List the products on the sale pages of the Arc'teryx store (arcteryx.com), one page at a time: each with its price, the price before the discount, currency, picture, rating, review count, badges and colours. tabs gives the sale pages the site's menu has now, such as women's and men's; pass one of their ids as tab to read it, without it the first one is read. When the store has no sale, tabs and deals are empty. The price of a product is the lowest of its colours. Pass next_cursor back as cursor until it is null. country sets the shipping region, among those with a store on arcteryx.com; Canada by default.

### How do I automatically list Arc'teryx deals on arcteryx.com?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/list_deals

### Is there a arcteryx.com API to list Arc'teryx deals?

You do not need one. "List Arc'teryx deals" drives the real arcteryx.com pages in a browser, so it works whether or not arcteryx.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor, country, language, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to arcteryx.com?

No. It only uses pages of arcteryx.com that are reachable without signing in.

### Does it change anything on arcteryx.com, or only read data?

It only reads. It looks things up on arcteryx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcteryx.com/list_deals
