# List Microsoft Store US deals

Automatically list Microsoft Store US deals on microsoft.com. List the deals of the Microsoft Store US: by default its main deals page (Deals), or another deals page by its id from tabs (for example surface-deals). Each deal card or product with its title, product id, link, configuration, deal label (for example "Save up to $900.00"), price and price before discount in USD as the page shows them (a "From" price for products with configurations), and badge. Returns the deals pages found on the page in tabs. Cards that promote a service of the store without a product, a price or a savings are left out. An unknown tab id is refused.

- Site: microsoft.com
- Address: `reduck/microsoft.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microsoft.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the store, by its id from tabs (for example sale or surface-deals). Omit for the main deals page (sale).

## Output

- `url` (string, required)
- `tabs` (array, required): The deals pages of the store found on this page; pass an id back as tab.
- `deals` (array, required)
- `tab` (string | null, optional): Id of the deals page that was read (the store can send a retired page to sale).
- `title` (string | null, optional): The heading of the deals page, e.g. Microsoft Store Cyber Week Deals.

## FAQ

### What does "List Microsoft Store US deals" do?

List the deals of the Microsoft Store US: by default its main deals page (Deals), or another deals page by its id from tabs (for example surface-deals). Each deal card or product with its title, product id, link, configuration, deal label (for example "Save up to $900.00"), price and price before discount in USD as the page shows them (a "From" price for products with configurations), and badge. Returns the deals pages found on the page in tabs. Cards that promote a service of the store without a product, a price or a savings are left out. An unknown tab id is refused.

### How do I automatically list Microsoft Store US deals on microsoft.com?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_deals

### Is there a microsoft.com API to list Microsoft Store US deals?

You do not need one. "List Microsoft Store US deals" drives the real microsoft.com pages in a browser, so it works whether or not microsoft.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title.

### Do I need to be logged in to microsoft.com?

No. It only uses pages of microsoft.com that are reachable without signing in.

### Does it change anything on microsoft.com, or only read data?

It only reads. It looks things up on microsoft.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microsoft.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microsoft.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microsoft.com/list_deals
