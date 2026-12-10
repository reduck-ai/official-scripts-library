# List Electronic Express deals

Automatically list Electronic Express deals on electronicexpress.com. List the products Electronic Express sells below their regular price on its Express Deals page, grouped by the page's category sections (televisions, home theater, personal audio, appliances...). tab picks one section by its id from tabs; without it, every section is returned. Each deal has the catalog id, URL, model, subtitle, picture, price, the struck-through price before the discount, the discount label (for example "20% OFF"), the star rating and review count, and its section. An unknown tab is refused with the sections the page has now.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page by its id from tabs of an earlier call (for example shop-television-deals). Omit for every section.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Electronic Express deals" do?

List the products Electronic Express sells below their regular price on its Express Deals page, grouped by the page's category sections (televisions, home theater, personal audio, appliances...). tab picks one section by its id from tabs; without it, every section is returned. Each deal has the catalog id, URL, model, subtitle, picture, price, the struck-through price before the discount, the discount label (for example "20% OFF"), the star rating and review count, and its section. An unknown tab is refused with the sections the page has now.

### How do I automatically list Electronic Express deals on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_deals

### Is there a electronicexpress.com API to list Electronic Express deals?

You do not need one. "List Electronic Express deals" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It only reads. It looks things up on electronicexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/list_deals
