# List Coppel Argentina deals

Automatically list Coppel Argentina deals on coppel.com.ar. List the reduced products of Coppel Argentina (coppel.com.ar). The store has no deals page in its menu, so the deals are the products of one main category, sorted by the site's "biggest discount" order, whose page shows a struck-through price before the discount. tabs lists the main categories of the store (for example electrodomesticos, tv-y-video, zapatillas), each with its id and name: pass one back as tab to read that category; without it, the first one is read. One page of up to 24 listed products at a time: pass page for the next while has_next_page is true. Each deal has its id, link (the input of get-product), name, brand, price and price before the discount in Argentine pesos, seller, picture and category. A category with no reduced product returns deals empty. An unknown tab fails with the list of tabs.

- Site: coppel.com.ar
- Address: `reduck/coppel.com.ar/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com.ar/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/list_deals
```

## Input

- `tab` (string, optional): The id of a main category, from tabs. Omit for the first one.
- `page` (integer, optional): Page of 24 listed products, from 1.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Coppel Argentina deals" do?

List the reduced products of Coppel Argentina (coppel.com.ar). The store has no deals page in its menu, so the deals are the products of one main category, sorted by the site's "biggest discount" order, whose page shows a struck-through price before the discount. tabs lists the main categories of the store (for example electrodomesticos, tv-y-video, zapatillas), each with its id and name: pass one back as tab to read that category; without it, the first one is read. One page of up to 24 listed products at a time: pass page for the next while has_next_page is true. Each deal has its id, link (the input of get-product), name, brand, price and price before the discount in Argentine pesos, seller, picture and category. A category with no reduced product returns deals empty. An unknown tab fails with the list of tabs.

### How do I automatically list Coppel Argentina deals on coppel.com.ar?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/list_deals

### Is there a coppel.com.ar API to list Coppel Argentina deals?

You do not need one. "List Coppel Argentina deals" drives the real coppel.com.ar pages in a browser, so it works whether or not coppel.com.ar offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to coppel.com.ar?

No. It only uses pages of coppel.com.ar that are reachable without signing in.

### Does it change anything on coppel.com.ar, or only read data?

It only reads. It looks things up on coppel.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com.ar/list_deals
