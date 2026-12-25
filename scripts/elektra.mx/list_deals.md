# List Elektra deals

Automatically list Elektra deals on elektra.mx. List the products of the Liquidaciones (clearance) page of elektra.mx (Mexico, in Spanish), one section at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock flag and category. tabs gives the sections of the page (perfumes, refurbished, video games, home appliances…), each with its name and id: pass an id as tab to read that section. Without tab, it reads the first section, which the page opens on. Pass next_cursor back as cursor for the next products; it is null at the end. A product shown at its regular price has a null list_price. An empty list means the section has no product now.

- Site: elektra.mx
- Address: `reduck/elektra.mx/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elektra.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elektra.mx/list_deals
```

## Input

- `tab` (string, optional): A section, by its id from tabs. Omit for the first section of the page.
- `limit` (integer, optional): Products per page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Elektra deals" do?

List the products of the Liquidaciones (clearance) page of elektra.mx (Mexico, in Spanish), one section at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock flag and category. tabs gives the sections of the page (perfumes, refurbished, video games, home appliances…), each with its name and id: pass an id as tab to read that section. Without tab, it reads the first section, which the page opens on. Pass next_cursor back as cursor for the next products; it is null at the end. A product shown at its regular price has a null list_price. An empty list means the section has no product now.

### How do I automatically list Elektra deals on elektra.mx?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/list_deals

### Is there a elektra.mx API to list Elektra deals?

You do not need one. "List Elektra deals" drives the real elektra.mx pages in a browser, so it works whether or not elektra.mx offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor.

### What does it return?

It returns tab, tabs, deals, total, next_cursor.

### Do I need to be logged in to elektra.mx?

No. It only uses pages of elektra.mx that are reachable without signing in.

### Does it change anything on elektra.mx, or only read data?

It only reads. It looks things up on elektra.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elektra.mx/list_deals
