# List Jabra US deals

Automatically list Jabra US deals on jabra.com. List the products on Jabra's US deals page (www.jabra.com/deals), section by section: each product family's name, page URL, buy page URL, picture, colors, the "from" price and the price before the discount in US dollars, the discount percent and the store's callout, as the page shows them. A product the page lists without a discount has no price before discount. tabs lists the sections of the deals page; pass a tab id to read one section only. When the store runs no deal, the page can be gone or list nothing: deals is then empty. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: jabra.com
- Address: `reduck/jabra.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs. Omit to read every section.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Jabra US deals" do?

List the products on Jabra's US deals page (www.jabra.com/deals), section by section: each product family's name, page URL, buy page URL, picture, colors, the "from" price and the price before the discount in US dollars, the discount percent and the store's callout, as the page shows them. A product the page lists without a discount has no price before discount. tabs lists the sections of the deals page; pass a tab id to read one section only. When the store runs no deal, the page can be gone or list nothing: deals is then empty. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically list Jabra US deals on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_deals

### Is there a jabra.com API to list Jabra US deals?

You do not need one. "List Jabra US deals" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It only reads. It looks things up on jabra.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/list_deals
