# List Belsimpel deals

Automatically list Belsimpel deals on belsimpel.nl. List the deals of Belsimpel.nl's deals page (Prijsbrekers): phones with a subscription, Sim Only plans, phones alone, smartwatches, audio and gadgets. Each deal has its name, URL, id, picture, deal label as the page writes it (for example "Prijsbreker", "Toestel cadeau t.w.v. €339"), price in euros with its label, the struck-through price with its label when the card shows one (for example 1199 "adviesprijs Google"), every cost line of the card (a subscription card shows a monthly price and a one-time device price), stock line, rating out of 5 and review count when shown, and the section it is in. Returns the page's sections in tabs; pass a tab id to read one section only. When Belsimpel refuses this browser, the run fails with cause "blocked": run it again on another browser, from the Netherlands.

- Site: belsimpel.nl
- Address: `reduck/belsimpel.nl/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belsimpel.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs (for example losse_telefoons for phones alone, phone_with_subscription, Sim_Only, smartwatches, Audio, gadgets). Omit for every section.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)

## FAQ

### What does "List Belsimpel deals" do?

List the deals of Belsimpel.nl's deals page (Prijsbrekers): phones with a subscription, Sim Only plans, phones alone, smartwatches, audio and gadgets. Each deal has its name, URL, id, picture, deal label as the page writes it (for example "Prijsbreker", "Toestel cadeau t.w.v. €339"), price in euros with its label, the struck-through price with its label when the card shows one (for example 1199 "adviesprijs Google"), every cost line of the card (a subscription card shows a monthly price and a one-time device price), stock line, rating out of 5 and review count when shown, and the section it is in. Returns the page's sections in tabs; pass a tab id to read one section only. When Belsimpel refuses this browser, the run fails with cause "blocked": run it again on another browser, from the Netherlands.

### How do I automatically list Belsimpel deals on belsimpel.nl?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/list_deals

### Is there a belsimpel.nl API to list Belsimpel deals?

You do not need one. "List Belsimpel deals" drives the real belsimpel.nl pages in a browser, so it works whether or not belsimpel.nl offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to belsimpel.nl?

No. It only uses pages of belsimpel.nl that are reachable without signing in.

### Does it change anything on belsimpel.nl, or only read data?

It only reads. It looks things up on belsimpel.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belsimpel.nl/list_deals
