# List Grain de Malice deals

Automatically list Grain de Malice deals on graindemalice.fr. List the reduced products of the Grain de Malice women's clothing shop (graindemalice.fr). Without tab, reads its "Bonnes Affaires" page; tab reads another deals page of its menu (a category of Bonnes Affaires, or a Jours Fidélité page), by an id from tabs. Returns one page of 24 deals, each with its id, url, name, price, the price before the discount, the discount as shown ("-51%"), badges, colours, pictures, rating and review count, plus total, has_next_page and tabs: the deals pages of the site's menu, each with its id and name. When a deals page has no product, deals is empty.

- Site: graindemalice.fr
- Address: `reduck/graindemalice.fr/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/graindemalice.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, e.g. "promo/robes-femme". Default: the Bonnes Affaires page ("bonnes-affaires-femme").
- `page` (integer, optional): Result page, 24 deals a page.
- `sort` (string, optional): Sort order: relevance (the site's default), price_asc, price_desc, newest, best_sellers.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)

## FAQ

### What does "List Grain de Malice deals" do?

List the reduced products of the Grain de Malice women's clothing shop (graindemalice.fr). Without tab, reads its "Bonnes Affaires" page; tab reads another deals page of its menu (a category of Bonnes Affaires, or a Jours Fidélité page), by an id from tabs. Returns one page of 24 deals, each with its id, url, name, price, the price before the discount, the discount as shown ("-51%"), badges, colours, pictures, rating and review count, plus total, has_next_page and tabs: the deals pages of the site's menu, each with its id and name. When a deals page has no product, deals is empty.

### How do I automatically list Grain de Malice deals on graindemalice.fr?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/list_deals

### Is there a graindemalice.fr API to list Grain de Malice deals?

You do not need one. "List Grain de Malice deals" drives the real graindemalice.fr pages in a browser, so it works whether or not graindemalice.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to graindemalice.fr?

No. It only uses pages of graindemalice.fr that are reachable without signing in.

### Does it change anything on graindemalice.fr, or only read data?

It only reads. It looks things up on graindemalice.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/graindemalice.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/graindemalice.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/graindemalice.fr/list_deals
