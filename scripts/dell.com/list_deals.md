# List Dell deals

Automatically list Dell deals on dell.com. List the deals of the Dell US store's Deals page (Top Deals by default, or one of its tabs: Laptop, Desktop, Gaming, Monitor, PC Accessories, Business PC Deals): each product's id, name, link, deal price, price before the discount (estimated value), savings, discount percent, rating, review count, picture and delivery line. Returns the page's tabs, with the id to pass back as tab. Optional ZIP code for the delivery lines.

- Site: dell.com
- Address: `reduck/dell.com/list_deals`
- Updated: 2026-12-21 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dell.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dell.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Deals page, by its id from tabs (e.g. "monitor-deals"). Omit for the page's first tab, Top Deals.
- `zipCode` (string, optional): A US ZIP code the delivery lines are for, e.g. "10001". Without it, the store picks one from the visitor's address.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of every price: USD.
- `total_results` (integer | null, required)

## FAQ

### What does "List Dell deals" do?

List the deals of the Dell US store's Deals page (Top Deals by default, or one of its tabs: Laptop, Desktop, Gaming, Monitor, PC Accessories, Business PC Deals): each product's id, name, link, deal price, price before the discount (estimated value), savings, discount percent, rating, review count, picture and delivery line. Returns the page's tabs, with the id to pass back as tab. Optional ZIP code for the delivery lines.

### How do I automatically list Dell deals on dell.com?

Ask an AI agent connected to Reduck to run reduck/dell.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dell.com/list_deals

### Is there a dell.com API to list Dell deals?

You do not need one. "List Dell deals" drives the real dell.com pages in a browser, so it works whether or not dell.com offers an API for this.

### What information do I need to provide?

Optional: tab, zipCode.

### What does it return?

It returns tab, url, tabs, deals, currency, total_results.

### Do I need to be logged in to dell.com?

No. It only uses pages of dell.com that are reachable without signing in.

### Does it change anything on dell.com, or only read data?

It only reads. It looks things up on dell.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dell.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dell.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dell.com/list_deals
