# List Agata Meble deals

Automatically list Agata Meble deals on agatameble.pl. The reduced products of agatameble.pl (Agata, Polish furniture and home shop), 40 a page, from its sale page ("Wyprzedaż"): price in PLN, price before the discount, lowest price of the last 30 days, badges, shipping time and rating. Also lists the deals pages in tabs, whose id can be passed back as tab. An empty list when the page has no product today.

- Site: agatameble.pl
- Address: `reduck/agatameble.pl/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agatameble.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs: "wyprzedaz" (sale, the default).
- `page` (integer, optional): The page of products, 40 a page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Agata Meble deals" do?

The reduced products of agatameble.pl (Agata, Polish furniture and home shop), 40 a page, from its sale page ("Wyprzedaż"): price in PLN, price before the discount, lowest price of the last 30 days, badges, shipping time and rating. Also lists the deals pages in tabs, whose id can be passed back as tab. An empty list when the page has no product today.

### How do I automatically list Agata Meble deals on agatameble.pl?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/list_deals

### Is there a agatameble.pl API to list Agata Meble deals?

You do not need one. "List Agata Meble deals" drives the real agatameble.pl pages in a browser, so it works whether or not agatameble.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, total_pages, total_results.

### Do I need to be logged in to agatameble.pl?

No. It only uses pages of agatameble.pl that are reachable without signing in.

### Does it change anything on agatameble.pl, or only read data?

It only reads. It looks things up on agatameble.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agatameble.pl/list_deals
