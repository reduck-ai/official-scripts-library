# List 1&1 deals

Automatically list 1&1 deals on 1und1.de. List the offers of 1&1 (1und1.de) in the "Top-Angebote" section of a device category: smartphones (the default), tablets or laptops, the places its menu links to as its offers. Each deal has its name, its starting monthly price with the page's prefix ("ab") and unit, the example contract the price is for, its picture and the link of its offer page. 1&1 strikes through no price on these offers: list_price is null. tabs lists the three places, by the id that tab takes. An empty list means the section shows no offer today.

- Site: 1und1.de
- Address: `reduck/1und1.de/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1und1.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1und1.de/list_deals
```

## Input

- `tab` (string, optional): The place to read, from tabs: smartphones (default), tablets or laptops.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List 1&1 deals" do?

List the offers of 1&1 (1und1.de) in the "Top-Angebote" section of a device category: smartphones (the default), tablets or laptops, the places its menu links to as its offers. Each deal has its name, its starting monthly price with the page's prefix ("ab") and unit, the example contract the price is for, its picture and the link of its offer page. 1&1 strikes through no price on these offers: list_price is null. tabs lists the three places, by the id that tab takes. An empty list means the section shows no offer today.

### How do I automatically list 1&1 deals on 1und1.de?

Ask an AI agent connected to Reduck to run reduck/1und1.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/list_deals

### Is there a 1und1.de API to list 1&1 deals?

You do not need one. "List 1&1 deals" drives the real 1und1.de pages in a browser, so it works whether or not 1und1.de offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency.

### Do I need to be logged in to 1und1.de?

No. It only uses pages of 1und1.de that are reachable without signing in.

### Does it change anything on 1und1.de, or only read data?

It only reads. It looks things up on 1und1.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1und1.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1und1.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1und1.de/list_deals
