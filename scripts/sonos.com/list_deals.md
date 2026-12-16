# List Sonos US deals

Automatically list Sonos US deals on sonos.com. List the products on the deals pages of Sonos's US store (sonos.com/en-us): its promotional offers page and its certified refurbished page. Each product comes with its name, descriptor, URL, sale price and price before the discount in USD (with the text the page writes), the discount badge and saving message the tile shows, rating, picture and colors. Returns the deals pages in tabs; pass one id back as tab (promotional-offers, the default, or certified-refurbished). A product the page shows without a reduction comes with list_price null.

- Site: sonos.com
- Address: `reduck/sonos.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_deals
```

## Input

- `tab` (string, optional): Deals page to read, by its id from tabs.

## Output

- `tab` (string, required): Deals page read.
- `url` (string, required): Page read.
- `tabs` (array, required): The deals pages of the store.
- `deals` (array, required): Products of the page in page order. Empty when it shows none.

## FAQ

### What does "List Sonos US deals" do?

List the products on the deals pages of Sonos's US store (sonos.com/en-us): its promotional offers page and its certified refurbished page. Each product comes with its name, descriptor, URL, sale price and price before the discount in USD (with the text the page writes), the discount badge and saving message the tile shows, rating, picture and colors. Returns the deals pages in tabs; pass one id back as tab (promotional-offers, the default, or certified-refurbished). A product the page shows without a reduction comes with list_price null.

### How do I automatically list Sonos US deals on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_deals

### Is there a sonos.com API to list Sonos US deals?

You do not need one. "List Sonos US deals" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It only reads. It looks things up on sonos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/list_deals
