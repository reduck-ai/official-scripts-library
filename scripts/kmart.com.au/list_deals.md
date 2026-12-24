# List Kmart Australia clearance deals

Automatically list Kmart Australia clearance deals on kmart.com.au. List the products of kmart.com.au's Clearance pages, Kmart's place for products reduced to clear, 60 at a time: id, url, name, brand, price and the struck-through was price in Australian dollars when the card shows one, picture, rating, review count, sellers, badges. Without tab it reads Shop All Clearance; tabs lists the clearance sections the page offers (womens, mens, kids, baby, toys, home and living, pets, online exclusives, activewear), whose id goes back as tab. Optional sort, page and filters as facet:value from facets. A section with nothing on clearance returns an empty list.

- Site: kmart.com.au
- Address: `reduck/kmart.com.au/list_deals`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kmart.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/list_deals
```

## Input

- `tab` (string, optional): A clearance section, by its id from tabs, e.g. home-and-living/home-and-living-clearance. Omit for Shop All Clearance.
- `page` (integer, optional): Result page, 60 a page.
- `sort` (string, optional): Sort order: relevance (the default), newest, price-asc, price-desc.
- `filters` (array, optional): Filters as facet:value, from facets of an earlier call, e.g. "Category:Kitchen Appliances".

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `facets` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Kmart Australia clearance deals" do?

List the products of kmart.com.au's Clearance pages, Kmart's place for products reduced to clear, 60 at a time: id, url, name, brand, price and the struck-through was price in Australian dollars when the card shows one, picture, rating, review count, sellers, badges. Without tab it reads Shop All Clearance; tabs lists the clearance sections the page offers (womens, mens, kids, baby, toys, home and living, pets, online exclusives, activewear), whose id goes back as tab. Optional sort, page and filters as facet:value from facets. A section with nothing on clearance returns an empty list.

### How do I automatically list Kmart Australia clearance deals on kmart.com.au?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/list_deals

### Is there a kmart.com.au API to list Kmart Australia clearance deals?

You do not need one. "List Kmart Australia clearance deals" drives the real kmart.com.au pages in a browser, so it works whether or not kmart.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, total, facets, currency, has_next_page.

### Do I need to be logged in to kmart.com.au?

No. It only uses pages of kmart.com.au that are reachable without signing in.

### Does it change anything on kmart.com.au, or only read data?

It only reads. It looks things up on kmart.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kmart.com.au/list_deals
