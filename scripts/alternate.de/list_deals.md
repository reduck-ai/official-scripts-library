# List Alternate deals

Automatically list Alternate deals on alternate.de. List the deals of Alternate Germany (alternate.de, the German store) from its TagesDeals page: each deal with its Alternate product id (Art.-Nr.), name, brand, variant line, link, image, deal price and the struck-through price before it (the manufacturer's UVP or Alternate's earlier price, when the card shows one) in euros, VAT included, its badges (Adventsdeal, Wochendeal), the share still available at the deal price and the countdown as the page writes them, rating and review count, availability and key specifications. The page shows its sections together (TAGESDEALS, the deals of the day; WOCHENDEALS, the deals of the week): tabs lists them, and each deal names its section in tab. Shipping and delivery are null: a deal card shows neither, Get Alternate product gives them. Run it with a German address (browser "cloud", country "DE"): Alternate shows a datacenter browser higher prices.

- Site: alternate.de
- Address: `reduck/alternate.de/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alternate.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alternate.de/list_deals
```

## Input

It takes no input.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required): The sections of the deals page, in its order.
- `deals` (array, required)

## FAQ

### What does "List Alternate deals" do?

List the deals of Alternate Germany (alternate.de, the German store) from its TagesDeals page: each deal with its Alternate product id (Art.-Nr.), name, brand, variant line, link, image, deal price and the struck-through price before it (the manufacturer's UVP or Alternate's earlier price, when the card shows one) in euros, VAT included, its badges (Adventsdeal, Wochendeal), the share still available at the deal price and the countdown as the page writes them, rating and review count, availability and key specifications. The page shows its sections together (TAGESDEALS, the deals of the day; WOCHENDEALS, the deals of the week): tabs lists them, and each deal names its section in tab. Shipping and delivery are null: a deal card shows neither, Get Alternate product gives them. Run it with a German address (browser "cloud", country "DE"): Alternate shows a datacenter browser higher prices.

### How do I automatically list Alternate deals on alternate.de?

Ask an AI agent connected to Reduck to run reduck/alternate.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/list_deals

### Is there a alternate.de API to list Alternate deals?

You do not need one. "List Alternate deals" drives the real alternate.de pages in a browser, so it works whether or not alternate.de offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to alternate.de?

No. It only uses pages of alternate.de that are reachable without signing in.

### Does it change anything on alternate.de, or only read data?

It only reads. It looks things up on alternate.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.de/list_deals
