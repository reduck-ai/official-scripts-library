# List Sony Store Germany deals

Automatically list Sony Store Germany deals on sony.de. Lists the products of a deals place of the Sony Store Germany (current offers, or the Outlet Store), each with its price, its price before the discount and its promotions, and the deals places of the site in tabs.

- Site: sony.de
- Address: `reduck/sony.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/list_deals
```

## Input

- `tab` (string, optional): The deals place to list, by its id: "angebote" (the current offers of the Sony Store home page, the default) or "outlet" (the refurbished products of the Sony Outlet Store). The output's tabs give them.

## Output

- `tab` (string, optional)
- `url` (string, optional)
- `tabs` (array, optional): The deals places of the site: pass an id as tab.
- `deals` (array, optional): Every product of the deals place, in the order of the page. original_price is null for a product that is not reduced.

## FAQ

### What does "List Sony Store Germany deals" do?

Lists the products of a deals place of the Sony Store Germany (current offers, or the Outlet Store), each with its price, its price before the discount and its promotions, and the deals places of the site in tabs.

### How do I automatically list Sony Store Germany deals on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/list_deals

### Is there a sony.de API to list Sony Store Germany deals?

You do not need one. "List Sony Store Germany deals" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It only reads. It looks things up on sony.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/list_deals
