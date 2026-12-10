# List Bose US deals

Automatically list Bose US deals on bose.com. List the products on the deals pages of Bose's US store (bose.com): the sale pages its menu links (such as the holiday sale) and its certified refurbished page. Returns the deals pages found in the menu in tabs (pass one id back as tab; without it the first sale page is read), and each product the page shows with its name, product id, variant id and color, URL, price and price before the discount in USD, the amount off, stock, rating and review count, and picture. A product shown without a reduction comes with list_price null.

- Site: bose.com
- Address: `reduck/bose.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/list_deals
```

## Input

- `tab` (string, optional): Deals page to read, by its id from tabs (e.g. holiday-sale, refurbished). Default: the first sale page of the menu.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required): URL of the deals page read.
- `tabs` (array, required): The deals pages the store's menu links.
- `deals` (array, required): Products of the page in page order. Empty when it shows none.

## FAQ

### What does "List Bose US deals" do?

List the products on the deals pages of Bose's US store (bose.com): the sale pages its menu links (such as the holiday sale) and its certified refurbished page. Returns the deals pages found in the menu in tabs (pass one id back as tab; without it the first sale page is read), and each product the page shows with its name, product id, variant id and color, URL, price and price before the discount in USD, the amount off, stock, rating and review count, and picture. A product shown without a reduction comes with list_price null.

### How do I automatically list Bose US deals on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/list_deals

### Is there a bose.com API to list Bose US deals?

You do not need one. "List Bose US deals" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/list_deals
