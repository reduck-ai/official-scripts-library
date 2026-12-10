# List BenQ US deals

Automatically list BenQ US deals on benq.com. List the products the BenQ US store (benq.com/en-us) sells below their regular price on its deals page, section by section (for example Monitor Deals, Projector Deals): each product's model, full name, SKU, URL, image, price and price before the discount with their labels as the page writes them, the saving label (for example "Save $ 50"), the ribbon shown on the tile, and its availability. Returns the page's sections in tabs; pass a tab id to read that section only, or omit it to read every section. A section with no deal today returns no products for it.

- Site: benq.com
- Address: `reduck/benq.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs (for example monitor-deals). Omit to read every section.

## Output

- `url` (string, required): The deals page read.
- `tabs` (array, required): The sections of the deals page.
- `deals` (array, required): The products the page shows in the sections read, in page order.
- `tab` (string | null, optional): The tab asked for, or null for every section.

## FAQ

### What does "List BenQ US deals" do?

List the products the BenQ US store (benq.com/en-us) sells below their regular price on its deals page, section by section (for example Monitor Deals, Projector Deals): each product's model, full name, SKU, URL, image, price and price before the discount with their labels as the page writes them, the saving label (for example "Save $ 50"), the ribbon shown on the tile, and its availability. Returns the page's sections in tabs; pass a tab id to read that section only, or omit it to read every section. A section with no deal today returns no products for it.

### How do I automatically list BenQ US deals on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/list_deals

### Is there a benq.com API to list BenQ US deals?

You do not need one. "List BenQ US deals" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It only reads. It looks things up on benq.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/list_deals
