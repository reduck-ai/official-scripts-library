# List G2A deals

Automatically list G2A deals on g2a.com. List the reduced products of a G2A.COM sale page (the sales its top menu links to, such as the seasonal sale, software deals or Random Weekend), in G2A's Polish store, in PLN. Returns the sale pages found in the menu in tabs, each with an id; pass one as tab to read that page, or leave it out to read the first one. Each deal has its id, URL, name, price, price before the discount and the discount label as G2A shows them, its picture, its platform, type and region, and the section of the page it sits in. Products of the page shown without a price before a discount are counted in other_products, not listed. A sale page that has no reduced product today returns deals empty. A tab that no longer exists fails with an error that says so.

- Site: g2a.com
- Address: `reduck/g2a.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/g2a.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/g2a.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale page, from the tabs of an earlier result, e.g. "software-deals" or "best-deals/random-keys". Omit to read the first sale page of G2A's top menu.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `currency` (string | null, optional)
- `other_products` (integer, optional)

## FAQ

### What does "List G2A deals" do?

List the reduced products of a G2A.COM sale page (the sales its top menu links to, such as the seasonal sale, software deals or Random Weekend), in G2A's Polish store, in PLN. Returns the sale pages found in the menu in tabs, each with an id; pass one as tab to read that page, or leave it out to read the first one. Each deal has its id, URL, name, price, price before the discount and the discount label as G2A shows them, its picture, its platform, type and region, and the section of the page it sits in. Products of the page shown without a price before a discount are counted in other_products, not listed. A sale page that has no reduced product today returns deals empty. A tab that no longer exists fails with an error that says so.

### How do I automatically list G2A deals on g2a.com?

Ask an AI agent connected to Reduck to run reduck/g2a.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/list_deals

### Is there a g2a.com API to list G2A deals?

You do not need one. "List G2A deals" drives the real g2a.com pages in a browser, so it works whether or not g2a.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency, other_products.

### Do I need to be logged in to g2a.com?

No. It only uses pages of g2a.com that are reachable without signing in.

### Does it change anything on g2a.com, or only read data?

It only reads. It looks things up on g2a.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/g2a.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/g2a.com/list_deals
