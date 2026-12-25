# List Continente deals

Automatically list Continente deals on continente.pt. List the products of Continente Online's deals page (Oportunidades, continente.pt), or of one of its deals sections by the id from tabs. Each deal has its id, link, name, brand, price in euros, the price before the discount and its label (PVPR) when the card shows one, the discount badge (for example "Mais de 10 %"), the price per unit, the pack size, its picture and the "Indisponível" line when it is unavailable. Returns the deals sections the page links to in tabs. In a section, pass next_cursor back as cursor for the next page; it is null on the last page. A card without a price before discount has list_price null.

- Site: continente.pt
- Address: `reduck/continente.pt/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/continente.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/continente.pt/list_deals
```

## Input

- `tab` (string, optional): A deals section, by its id from tabs (for example ingredientes-para-doces/menos-que-pvpr). Omit for the deals page itself.
- `cursor` (integer, optional): next_cursor of the previous page of a section; 0 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List Continente deals" do?

List the products of Continente Online's deals page (Oportunidades, continente.pt), or of one of its deals sections by the id from tabs. Each deal has its id, link, name, brand, price in euros, the price before the discount and its label (PVPR) when the card shows one, the discount badge (for example "Mais de 10 %"), the price per unit, the pack size, its picture and the "Indisponível" line when it is unavailable. Returns the deals sections the page links to in tabs. In a section, pass next_cursor back as cursor for the next page; it is null on the last page. A card without a price before discount has list_price null.

### How do I automatically list Continente deals on continente.pt?

Ask an AI agent connected to Reduck to run reduck/continente.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/list_deals

### Is there a continente.pt API to list Continente deals?

You do not need one. "List Continente deals" drives the real continente.pt pages in a browser, so it works whether or not continente.pt offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor.

### Do I need to be logged in to continente.pt?

No. It only uses pages of continente.pt that are reachable without signing in.

### Does it change anything on continente.pt, or only read data?

It only reads. It looks things up on continente.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/continente.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/continente.pt/list_deals
