# List Bauhaus Türkiye deals

Automatically list Bauhaus Türkiye deals on bauhaus.com.tr. Lists the reduced products of bauhaus.com.tr (Bauhaus Türkiye) from its deals page (Fırsatlar), 24 per page: price, price before discount, discount, pictures, rating, free shipping and badges, with the count the page shows. `tabs` lists the deals places of the site's menu; pass one's id as `tab` to read it. Prices are in Turkish lira.

- Site: bauhaus.com.tr
- Address: `reduck/bauhaus.com.tr/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/list_deals
```

## Input

- `tab` (string, optional): The id of a place from `tabs`; firsatlar (the site's Fırsatlar page) by default.
- `page` (integer, optional): Page of the list, 24 products each.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bauhaus Türkiye deals" do?

Lists the reduced products of bauhaus.com.tr (Bauhaus Türkiye) from its deals page (Fırsatlar), 24 per page: price, price before discount, discount, pictures, rating, free shipping and badges, with the count the page shows. `tabs` lists the deals places of the site's menu; pass one's id as `tab` to read it. Prices are in Turkish lira.

### How do I automatically list Bauhaus Türkiye deals on bauhaus.com.tr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/list_deals

### Is there a bauhaus.com.tr API to list Bauhaus Türkiye deals?

You do not need one. "List Bauhaus Türkiye deals" drives the real bauhaus.com.tr pages in a browser, so it works whether or not bauhaus.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, total_results.

### Do I need to be logged in to bauhaus.com.tr?

No. It only uses pages of bauhaus.com.tr that are reachable without signing in.

### Does it change anything on bauhaus.com.tr, or only read data?

It only reads. It looks things up on bauhaus.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.com.tr/list_deals
