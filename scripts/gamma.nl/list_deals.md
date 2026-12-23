# List GAMMA.nl deals

Automatically list GAMMA.nl deals on gamma.nl. List the promotions of GAMMA Netherlands (gamma.nl) from its Acties en aanbiedingen page, and the products of one promotion, 24 a page. tabs gives each promotion of the page with its title (for example "35% korting op alle GAMMA jaloezieën") and an id; pass that id as tab to read its products, or leave tab out to read the first promotion. Each deal has its id, name, URL, price in euros, the GAMMA Voordeelpas price when the card shows one, struck-through price when shown, picture, rating, review count and the promotion line of its card. Most GAMMA promotions are for holders of the free GAMMA Voordeelpas.

- Site: gamma.nl
- Address: `reduck/gamma.nl/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamma.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamma.nl/list_deals
```

## Input

- `tab` (string, optional): A promotion, by its id from tabs (for example PR-1108694). Omit for the first promotion of the page.
- `page` (integer, optional): Page of the promotion's products. has_next_page says when to stop.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List GAMMA.nl deals" do?

List the promotions of GAMMA Netherlands (gamma.nl) from its Acties en aanbiedingen page, and the products of one promotion, 24 a page. tabs gives each promotion of the page with its title (for example "35% korting op alle GAMMA jaloezieën") and an id; pass that id as tab to read its products, or leave tab out to read the first promotion. Each deal has its id, name, URL, price in euros, the GAMMA Voordeelpas price when the card shows one, struck-through price when shown, picture, rating, review count and the promotion line of its card. Most GAMMA promotions are for holders of the free GAMMA Voordeelpas.

### How do I automatically list GAMMA.nl deals on gamma.nl?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/list_deals

### Is there a gamma.nl API to list GAMMA.nl deals?

You do not need one. "List GAMMA.nl deals" drives the real gamma.nl pages in a browser, so it works whether or not gamma.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to gamma.nl?

No. It only uses pages of gamma.nl that are reachable without signing in.

### Does it change anything on gamma.nl, or only read data?

It only reads. It looks things up on gamma.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamma.nl/list_deals
