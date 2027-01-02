# List Citizen watch deals

Automatically list Citizen watch deals on citizenwatch.com. List the watches that the US store of citizenwatch.com sells below their regular price: those of its Sale page, or of another section given by tab. Returns in deals only the watches whose card strikes a price through, each with its id (model number), name, url, price, list_price, currency, rating, review_count, picture and badges. tabs gives the sections of the site (Sale, Men's, Women's, Gifts and their parts), whose id tab takes. The Sale page is short: most of the store's reduced watches are in the Men's and Women's sections. One call reads one page of a section, 48 watches, so deals can hold fewer, or none; next_cursor reads the next page and is null on the last one. Prices are in US dollars. A section that does not exist fails with an error that says so.

- Site: citizenwatch.com
- Address: `reduck/citizenwatch.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citizenwatch.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/list_deals
```

## Input

- `tab` (string, optional): A section of the site, by its id from tabs, for example mens or womens. The Sale page by default.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string | null, required): The section read. The site can open another one for some: collabs opens disney.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The reduced products of this page of the section. Empty when it has none.
- `heading` (string | null, required)
- `next_cursor` (integer | null, required)
- `total_products` (integer, required): Every product of the section, reduced or not.

## FAQ

### What does "List Citizen watch deals" do?

List the watches that the US store of citizenwatch.com sells below their regular price: those of its Sale page, or of another section given by tab. Returns in deals only the watches whose card strikes a price through, each with its id (model number), name, url, price, list_price, currency, rating, review_count, picture and badges. tabs gives the sections of the site (Sale, Men's, Women's, Gifts and their parts), whose id tab takes. The Sale page is short: most of the store's reduced watches are in the Men's and Women's sections. One call reads one page of a section, 48 watches, so deals can hold fewer, or none; next_cursor reads the next page and is null on the last one. Prices are in US dollars. A section that does not exist fails with an error that says so.

### How do I automatically list Citizen watch deals on citizenwatch.com?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/list_deals

### Is there a citizenwatch.com API to list Citizen watch deals?

You do not need one. "List Citizen watch deals" drives the real citizenwatch.com pages in a browser, so it works whether or not citizenwatch.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, heading, next_cursor, total_products.

### Do I need to be logged in to citizenwatch.com?

No. It only uses pages of citizenwatch.com that are reachable without signing in.

### Does it change anything on citizenwatch.com, or only read data?

It only reads. It looks things up on citizenwatch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citizenwatch.com/list_deals
