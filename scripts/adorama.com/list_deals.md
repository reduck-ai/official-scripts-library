# List Adorama deals

Automatically list Adorama deals on adorama.com. List the deals Adorama.com shows now on its deals page (or another Adorama deals or landing page given by its link), in the page's order: each product's Adorama SKU, title, link, image, the section of the page it is in (for example "Camera Deals"), deal price and price before the deal with their labels as the page writes them, the savings badge (for example "SAVE $150"), brand, category, rating, review count and stock status. The page loads each section as it comes into view; the script reads all of them. A product shown in two sections is listed once per section. A link that is not an Adorama page fails with an error that says so.

- Site: adorama.com
- Address: `reduck/adorama.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_deals
```

## Input

- `url` (string, optional): Link of an Adorama deals page, for example https://www.adorama.com/g/deals (the default, which Adorama sends to its current deals event) or https://www.adorama.com/dailydeals.

## Output

- `url` (string, required): The page the deals were read from, after Adorama's redirects.
- `deals` (array, required): Every product tile of the page, in page order.
- `title` (string | null, optional): Title of the page.

## FAQ

### What does "List Adorama deals" do?

List the deals Adorama.com shows now on its deals page (or another Adorama deals or landing page given by its link), in the page's order: each product's Adorama SKU, title, link, image, the section of the page it is in (for example "Camera Deals"), deal price and price before the deal with their labels as the page writes them, the savings badge (for example "SAVE $150"), brand, category, rating, review count and stock status. The page loads each section as it comes into view; the script reads all of them. A product shown in two sections is listed once per section. A link that is not an Adorama page fails with an error that says so.

### How do I automatically list Adorama deals on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_deals

### Is there a adorama.com API to list Adorama deals?

You do not need one. "List Adorama deals" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Optional: url.

### What does it return?

It returns url, deals, title.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It only reads. It looks things up on adorama.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/list_deals
