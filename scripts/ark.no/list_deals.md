# List ARK deals

Automatically list ARK deals on ark.no. List the products that ark.no, the Norwegian bookshop ARK Bokhandel, sells below their regular price, up to 48 at a time. Without tab, it reads the products the site marks as clearance (Lagertømming) and campaign (Kampanje), across all departments, each with its price and its price before the discount in Norwegian kroner. tabs lists the site's price labels with their number of products: pass an id back as tab to read one alone. The labels Sjekk prisen and ARK-pris mark low prices with no price before, so list_price is null there; ARK-venn gives a price to members only, returned as member_price beside the price for everyone else. deals is empty when the site has no reduced product now. Pass next_cursor back as cursor for the next page. filters, with includeFilters, gives the values refinements takes.

- Site: ark.no
- Address: `reduck/ark.no/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ark.no/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ark.no/list_deals
```

## Input

- `tab` (string, optional): One price label of the site, by its id from tabs, for example Lagertømming. Omit for all reduced products.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinements` (array, optional): The site's filters as group:value, for example product_categories:leker. Take them from filters, with includeFilters.
- `includeFilters` (boolean, optional): Also return the filters the site offers for these products, with their values and counts.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required): Empty without includeFilters.
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List ARK deals" do?

List the products that ark.no, the Norwegian bookshop ARK Bokhandel, sells below their regular price, up to 48 at a time. Without tab, it reads the products the site marks as clearance (Lagertømming) and campaign (Kampanje), across all departments, each with its price and its price before the discount in Norwegian kroner. tabs lists the site's price labels with their number of products: pass an id back as tab to read one alone. The labels Sjekk prisen and ARK-pris mark low prices with no price before, so list_price is null there; ARK-venn gives a price to members only, returned as member_price beside the price for everyone else. deals is empty when the site has no reduced product now. Pass next_cursor back as cursor for the next page. filters, with includeFilters, gives the values refinements takes.

### How do I automatically list ARK deals on ark.no?

Ask an AI agent connected to Reduck to run reduck/ark.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/list_deals

### Is there a ark.no API to list ARK deals?

You do not need one. "List ARK deals" drives the real ark.no pages in a browser, so it works whether or not ark.no offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, refinements, includeFilters.

### What does it return?

It returns tab, url, tabs, deals, filters, next_cursor, total_results.

### Do I need to be logged in to ark.no?

No. It only uses pages of ark.no that are reachable without signing in.

### Does it change anything on ark.no, or only read data?

It only reads. It looks things up on ark.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ark.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ark.no/list_deals
