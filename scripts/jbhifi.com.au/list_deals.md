# List JB Hi-Fi deals

Automatically list JB Hi-Fi deals on jbhifi.com.au. List the reduced products of JB Hi-Fi Australia (jbhifi.com.au): by default its "Products on sale" page, or one deals page of its menu (This Week's Hottest Deals, TV deals, clearance, the current sale event) by the id from tabs. Returns the first page of that deals page as the site shows it (36 products), its total count and whether there are more, and the deals pages of the site's Deals and sale-event menus in tabs. Each product has its SKU, link, name, brand, price in AUD, the struck-through ticket price and the saving when the card shows them, when the reduced price ends, picture, rating, review count, badges and JB Hi-Fi's stock statement. Some deals pages (Red Hot Deals, multi-buy offers) list products at a low price with no ticket price: those have no list_price. Tabs change with the site's sale events.

- Site: jbhifi.com.au
- Address: `reduck/jbhifi.com.au/list_deals`
- Updated: 2026-12-20 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbhifi.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs (all-products-on-sale, this-weeks-hottest-deals, tvs/tv-clearance…). Default: Products on sale.
- `sort` (string, optional): Sort order of the site.

## Output

- `tab` (string, required): The id of the deals page read.
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `url` (string, optional)
- `has_more` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List JB Hi-Fi deals" do?

List the reduced products of JB Hi-Fi Australia (jbhifi.com.au): by default its "Products on sale" page, or one deals page of its menu (This Week's Hottest Deals, TV deals, clearance, the current sale event) by the id from tabs. Returns the first page of that deals page as the site shows it (36 products), its total count and whether there are more, and the deals pages of the site's Deals and sale-event menus in tabs. Each product has its SKU, link, name, brand, price in AUD, the struck-through ticket price and the saving when the card shows them, when the reduced price ends, picture, rating, review count, badges and JB Hi-Fi's stock statement. Some deals pages (Red Hot Deals, multi-buy offers) list products at a low price with no ticket price: those have no list_price. Tabs change with the site's sale events.

### How do I automatically list JB Hi-Fi deals on jbhifi.com.au?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/list_deals

### Is there a jbhifi.com.au API to list JB Hi-Fi deals?

You do not need one. "List JB Hi-Fi deals" drives the real jbhifi.com.au pages in a browser, so it works whether or not jbhifi.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, sort.

### What does it return?

It returns tab, url, tabs, deals, currency, has_more, total_results.

### Do I need to be logged in to jbhifi.com.au?

No. It only uses pages of jbhifi.com.au that are reachable without signing in.

### Does it change anything on jbhifi.com.au, or only read data?

It only reads. It looks things up on jbhifi.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbhifi.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbhifi.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbhifi.com.au/list_deals
