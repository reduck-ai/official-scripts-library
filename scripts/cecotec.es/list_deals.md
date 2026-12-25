# List Cecotec deals (cecotec.es)

Automatically list Cecotec deals (cecotec.es) on cecotec.es. Lists the products of Cecotec's official Spanish store that are sold below their regular price now: the products of its main categories that show a struck-through price, each with its price, the price before the discount, the offer's name (such as "OFERTA") and its end, stock and picture. Cecotec has no deals page of its own, so tabs lists the main categories of its menu: pass one id as tab to read that category only. deals is empty when no product of the place read is reduced.

- Site: cecotec.es
- Address: `reduck/cecotec.es/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cecotec.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cecotec.es/list_deals
```

## Input

- `tab` (string, optional): The id of one tab from tabs (a category slug, such as aspiradores-verticales), to read that category only. Default: every main category.

## Output

- `tabs` (array, required)
- `deals` (array, required)

## FAQ

### What does "List Cecotec deals (cecotec.es)" do?

Lists the products of Cecotec's official Spanish store that are sold below their regular price now: the products of its main categories that show a struck-through price, each with its price, the price before the discount, the offer's name (such as "OFERTA") and its end, stock and picture. Cecotec has no deals page of its own, so tabs lists the main categories of its menu: pass one id as tab to read that category only. deals is empty when no product of the place read is reduced.

### How do I automatically list Cecotec deals (cecotec.es) on cecotec.es?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/list_deals

### Is there a cecotec.es API to list Cecotec deals (cecotec.es)?

You do not need one. "List Cecotec deals (cecotec.es)" drives the real cecotec.es pages in a browser, so it works whether or not cecotec.es offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tabs, deals.

### Do I need to be logged in to cecotec.es?

No. It only uses pages of cecotec.es that are reachable without signing in.

### Does it change anything on cecotec.es, or only read data?

It only reads. It looks things up on cecotec.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cecotec.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cecotec.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cecotec.es/list_deals
