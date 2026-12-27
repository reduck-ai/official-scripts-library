# List BAUHAUS Hrvatska deals

Automatically list BAUHAUS Hrvatska deals on bauhaus.hr. List the products of bauhaus.hr's current offers page (Aktualne ponude, BAUHAUS Croatia), first page as the site shows it, up to 36: each product's id, URL, name, brand, attributes line, price in EUR, the crossed-out price and its label when the offer shows one, the reference price and 30-day best price lines, picture and online availability line. Offers from the catalogue can show no crossed-out price: their list price is null. Returns the deals places of the site in tabs; pass a tab id to read that place.

- Site: bauhaus.hr
- Address: `reduck/bauhaus.hr/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "List BAUHAUS Hrvatska deals" do?

List the products of bauhaus.hr's current offers page (Aktualne ponude, BAUHAUS Croatia), first page as the site shows it, up to 36: each product's id, URL, name, brand, attributes line, price in EUR, the crossed-out price and its label when the offer shows one, the reference price and 30-day best price lines, picture and online availability line. Offers from the catalogue can show no crossed-out price: their list price is null. Returns the deals places of the site in tabs; pass a tab id to read that place.

### How do I automatically list BAUHAUS Hrvatska deals on bauhaus.hr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/list_deals

### Is there a bauhaus.hr API to list BAUHAUS Hrvatska deals?

You do not need one. "List BAUHAUS Hrvatska deals" drives the real bauhaus.hr pages in a browser, so it works whether or not bauhaus.hr offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to bauhaus.hr?

No. It only uses pages of bauhaus.hr that are reachable without signing in.

### Does it change anything on bauhaus.hr, or only read data?

It only reads. It looks things up on bauhaus.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.hr/list_deals
