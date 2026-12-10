# List Crutchfield deals

Automatically list Crutchfield deals on crutchfield.com. List the deals and specials Crutchfield.com shows now for one department (car audio, home audio, TVs and video, headphones, marine, cameras, pro audio, health and fitness), one page of 20 at a time, in Crutchfield's order. For each product: Crutchfield item number, title, subtitle, link, image, brand, deal price and price before the deal (numbers and as the page writes them), the savings label (for example "Sale: $400.00 off") and its end ("ends 12/6") when the page shows one, rating, review count and stock status. Also gives the department's total number of deals and has_next_page; pass page for the next page. A page past the last one gives an empty list.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_deals
```

## Input

- `category` (string, required): Crutchfield department whose deals and specials to list.
- `page` (integer, optional): Page of 20 deals, from 1.

## Output

- `url` (string, required): The deals page read.
- `page` (integer, required): The page returned.
- `deals` (array, required): The deals of this page, in Crutchfield's order (sorted by specials).
- `title` (string | null, optional): Heading of the page.
- `has_next_page` (boolean, optional): True when more deals come after this page.
- `total_results` (integer | null, optional): Number of deals Crutchfield counts in the department; it counts each variant (color, finish), which a deal can group.

## FAQ

### What does "List Crutchfield deals" do?

List the deals and specials Crutchfield.com shows now for one department (car audio, home audio, TVs and video, headphones, marine, cameras, pro audio, health and fitness), one page of 20 at a time, in Crutchfield's order. For each product: Crutchfield item number, title, subtitle, link, image, brand, deal price and price before the deal (numbers and as the page writes them), the savings label (for example "Sale: $400.00 off") and its end ("ends 12/6") when the page shows one, rating, review count and stock status. Also gives the department's total number of deals and has_next_page; pass page for the next page. A page past the last one gives an empty list.

### How do I automatically list Crutchfield deals on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_deals

### Is there a crutchfield.com API to list Crutchfield deals?

You do not need one. "List Crutchfield deals" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Required: category. Optional: page.

### What does it return?

It returns url, page, deals, title, has_next_page, total_results.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/list_deals
