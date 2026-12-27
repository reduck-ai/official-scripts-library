# List Canadian Appliance Source deals

Automatically list Canadian Appliance Source deals on canadianappliance.ca. Lists the reduced products of canadianappliance.ca (Canadian Appliance Source), in CAD. Without a tab it reads the hot deals of the home page, each with its price and the saving the site shows. With a tab from the returned tabs (a main category of the menu), it reads one page of that category and keeps the products shown with an earlier, struck-through price. An empty deals list means the place shows no reduced product on that page.

- Site: canadianappliance.ca
- Address: `reduck/canadianappliance.ca/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadianappliance.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/list_deals
```

## Input

- `tab` (string, optional): An id from the tabs this script returns. Omit for the home page's hot deals.
- `page` (integer, optional): The page of a category tab.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `ships_to` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Canadian Appliance Source deals" do?

Lists the reduced products of canadianappliance.ca (Canadian Appliance Source), in CAD. Without a tab it reads the hot deals of the home page, each with its price and the saving the site shows. With a tab from the returned tabs (a main category of the menu), it reads one page of that category and keeps the products shown with an earlier, struck-through price. An empty deals list means the place shows no reduced product on that page.

### How do I automatically list Canadian Appliance Source deals on canadianappliance.ca?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/list_deals

### Is there a canadianappliance.ca API to list Canadian Appliance Source deals?

You do not need one. "List Canadian Appliance Source deals" drives the real canadianappliance.ca pages in a browser, so it works whether or not canadianappliance.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, ships_to, has_next_page.

### Do I need to be logged in to canadianappliance.ca?

No. It only uses pages of canadianappliance.ca that are reachable without signing in.

### Does it change anything on canadianappliance.ca, or only read data?

It only reads. It looks things up on canadianappliance.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadianappliance.ca/list_deals
