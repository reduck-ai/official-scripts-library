# List Blivakker deals

Automatically list Blivakker deals on blivakker.no. List the reduced products of blivakker.no, Norway's beauty shop: by default its sale page ("Salg"), or another deals page by its id from tabs ("Siste sjanse", "Medlemstilbud"). Each deal has its id, link, brand, name, price in NOK, price before the discount, the price label ("Tilbud:", "Medlemspris:") and its condition, savings ("Du sparer 123 kr"), badges such as "-40%", picture, stars, review count and stock. Optional sort (best sellers, A to Z, price, newest, highest discount, best rated) and skip for the next page. A deals page with nothing on it today returns an empty list.

- Site: blivakker.no
- Address: `reduck/blivakker.no/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blivakker.no/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blivakker.no/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (salg, siste-sjanse, medlemstilbud). Omit for salg.
- `skip` (integer, optional): How many deals to skip: next_skip of the previous page.
- `sort` (string, optional): Order of the deals. Omit for the site's default.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `heading` (string | null, optional)
- `next_skip` (integer | null, optional)

## FAQ

### What does "List Blivakker deals" do?

List the reduced products of blivakker.no, Norway's beauty shop: by default its sale page ("Salg"), or another deals page by its id from tabs ("Siste sjanse", "Medlemstilbud"). Each deal has its id, link, brand, name, price in NOK, price before the discount, the price label ("Tilbud:", "Medlemspris:") and its condition, savings ("Du sparer 123 kr"), badges such as "-40%", picture, stars, review count and stock. Optional sort (best sellers, A to Z, price, newest, highest discount, best rated) and skip for the next page. A deals page with nothing on it today returns an empty list.

### How do I automatically list Blivakker deals on blivakker.no?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/list_deals

### Is there a blivakker.no API to list Blivakker deals?

You do not need one. "List Blivakker deals" drives the real blivakker.no pages in a browser, so it works whether or not blivakker.no offers an API for this.

### What information do I need to provide?

Optional: tab, skip, sort.

### What does it return?

It returns tab, url, tabs, deals, heading, currency, next_skip.

### Do I need to be logged in to blivakker.no?

No. It only uses pages of blivakker.no that are reachable without signing in.

### Does it change anything on blivakker.no, or only read data?

It only reads. It looks things up on blivakker.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blivakker.no/list_deals
