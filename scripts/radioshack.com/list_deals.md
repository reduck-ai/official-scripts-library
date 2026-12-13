# List RadioShack deals

Automatically list RadioShack deals on radioshack.com. List the products RadioShack sells below their regular price on its deals collection (the Sales page its menu links as its current deals), one page at a time: each deal's product id, SKU, title, URL, picture, price, the MSRP it is compared to, and the discount label (for example "50% OFF"); plus the total number of deals, the deals places its menu links (tabs) and whether a next page exists. tab picks one of those places by its id; sort takes one of the page's sort options (position, name, price). Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US. The left-column filters are not arguments of this version.

- Site: radioshack.com
- Address: `reduck/radioshack.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals place from tabs (for example sales). Omit for the first one.
- `page` (integer, optional): The page of the list, 24 deals a page.
- `sort` (string, optional): One of the page's sort options: position (the site's default), name or price.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List RadioShack deals" do?

List the products RadioShack sells below their regular price on its deals collection (the Sales page its menu links as its current deals), one page at a time: each deal's product id, SKU, title, URL, picture, price, the MSRP it is compared to, and the discount label (for example "50% OFF"); plus the total number of deals, the deals places its menu links (tabs) and whether a next page exists. tab picks one of those places by its id; sort takes one of the page's sort options (position, name, price). Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US. The left-column filters are not arguments of this version.

### How do I automatically list RadioShack deals on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_deals

### Is there a radioshack.com API to list RadioShack deals?

You do not need one. "List RadioShack deals" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It only reads. It looks things up on radioshack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/list_deals
