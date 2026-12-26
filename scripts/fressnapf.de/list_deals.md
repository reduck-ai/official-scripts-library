# List Fressnapf.de deals

Automatically list Fressnapf.de deals on fressnapf.de. List the reduced products of the Fressnapf Germany pet shop, from its "Angebote" pages, one per animal (dog, cat, small animals, aquarium, garden pond and others the menu lists). Returns the deals of one of these pages, 48 a page, with their price in euros, the struck-through price, saving, Friends members' price, picture, rating and badges, plus tabs: the deals pages the site's menu lists, each with an id to pass back as tab. Without tab it reads the dog page, the first of the menu. sort takes the site's sort orders, such as savingsRelative for the biggest saving first. A page with no deal today returns an empty list.

- Site: fressnapf.de
- Address: `reduck/fressnapf.de/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fressnapf.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs (e.g. hund, katze, kleintier). Default: the first of the menu (hund).
- `page` (integer, optional): Result page, 48 deals a page.
- `sort` (string, optional): Sort order: sales (the default), topSeller, price-asc, price-desc, dateActivated, topRated, savingsRelative (biggest saving first).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Fressnapf.de deals" do?

List the reduced products of the Fressnapf Germany pet shop, from its "Angebote" pages, one per animal (dog, cat, small animals, aquarium, garden pond and others the menu lists). Returns the deals of one of these pages, 48 a page, with their price in euros, the struck-through price, saving, Friends members' price, picture, rating and badges, plus tabs: the deals pages the site's menu lists, each with an id to pass back as tab. Without tab it reads the dog page, the first of the menu. sort takes the site's sort orders, such as savingsRelative for the biggest saving first. A page with no deal today returns an empty list.

### How do I automatically list Fressnapf.de deals on fressnapf.de?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/list_deals

### Is there a fressnapf.de API to list Fressnapf.de deals?

You do not need one. "List Fressnapf.de deals" drives the real fressnapf.de pages in a browser, so it works whether or not fressnapf.de offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to fressnapf.de?

No. It only uses pages of fressnapf.de that are reachable without signing in.

### Does it change anything on fressnapf.de, or only read data?

It only reads. It looks things up on fressnapf.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fressnapf.de/list_deals
