# List Anker deals

Automatically list Anker deals on anker.com. List the reduced products on a sale page of the Anker store (anker.com: Anker, soundcore, eufy): each product's name, URL, price, the price before the discount or the saving as the card shows them, member price, badges, stock line, picture, and the tab it sits under. Also returns in tabs the sale pages that the store links now; pass one id back as tab to read that page, or omit tab to read the first one. The sale pages change with the season. When the store links none, or a page shows no reduced product, deals is empty and reason says so. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the German one. A price can need a code that Get Anker product gives.

- Site: anker.com
- Address: `reduck/anker.com/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anker.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anker.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the store, by its id from tabs (for example charging-deals). Omit to read the first one.
- `country` (string, optional): Country code of the store to read, for example DE or US.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `reason` (string | null, required): Why deals is empty. Null otherwise.
- `ships_to` (string | null, optional): The country and the language of the store, as the page names them. Null when it names none, or another store's.

## FAQ

### What does "List Anker deals" do?

List the reduced products on a sale page of the Anker store (anker.com: Anker, soundcore, eufy): each product's name, URL, price, the price before the discount or the saving as the card shows them, member price, badges, stock line, picture, and the tab it sits under. Also returns in tabs the sale pages that the store links now; pass one id back as tab to read that page, or omit tab to read the first one. The sale pages change with the season. When the store links none, or a page shows no reduced product, deals is empty and reason says so. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the German one. A price can need a code that Get Anker product gives.

### How do I automatically list Anker deals on anker.com?

Ask an AI agent connected to Reduck to run reduck/anker.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/list_deals

### Is there a anker.com API to list Anker deals?

You do not need one. "List Anker deals" drives the real anker.com pages in a browser, so it works whether or not anker.com offers an API for this.

### What information do I need to provide?

Optional: tab, country.

### What does it return?

It returns tab, url, tabs, deals, reason, ships_to.

### Do I need to be logged in to anker.com?

No. It only uses pages of anker.com that are reachable without signing in.

### Does it change anything on anker.com, or only read data?

It only reads. It looks things up on anker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anker.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anker.com/list_deals
