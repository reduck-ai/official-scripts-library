# List Alpinstore deals

Automatically list Alpinstore deals on alpinstore.com. List the reduced products of Alpinstore's Sale page, one page of up to 100 at a time: each product's id, URL, name, brand, deal price, struck-through price, discount badge, other badge, picture and listed sizes. Returns the deals places found (tabs) and the total count the page states. An empty sale returns an empty list.

- Site: alpinstore.com
- Address: `reduck/alpinstore.com/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpinstore.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs. Omit for the Sale page.
- `page` (integer, optional): Result page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Alpinstore deals" do?

List the reduced products of Alpinstore's Sale page, one page of up to 100 at a time: each product's id, URL, name, brand, deal price, struck-through price, discount badge, other badge, picture and listed sizes. Returns the deals places found (tabs) and the total count the page states. An empty sale returns an empty list.

### How do I automatically list Alpinstore deals on alpinstore.com?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/list_deals

### Is there a alpinstore.com API to list Alpinstore deals?

You do not need one. "List Alpinstore deals" drives the real alpinstore.com pages in a browser, so it works whether or not alpinstore.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to alpinstore.com?

No. It only uses pages of alpinstore.com that are reachable without signing in.

### Does it change anything on alpinstore.com, or only read data?

It only reads. It looks things up on alpinstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpinstore.com/list_deals
