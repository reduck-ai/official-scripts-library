# List B&Q (diy.com) deals

Automatically list B&Q (diy.com) deals on diy.com. List the products of B&Q's Offers & Clearance pages on diy.com, one page at a time: each product's id, URL, name, price, the price before the discount and the saving as B&Q writes it ("Save £35"), the badge ("Offer", "Clearance", "Price nailed"), its picture, rating and review count, and its delivery and collection lines. Without tab, it reads the main Offers page. tabs lists the offer pages the site links to (Christmas offers, Tools & equipment offers, Clearance…), each with an id to pass back as tab. These pages change with B&Q's sales. has_next_page says when there is another page.

- Site: diy.com
- Address: `reduck/diy.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diy.com/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs (for example offers/tools-equipment-offers or clearance). Omit for the main Offers page.
- `page` (integer, optional): Page of the listing. has_next_page says when to stop.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List B&Q (diy.com) deals" do?

List the products of B&Q's Offers & Clearance pages on diy.com, one page at a time: each product's id, URL, name, price, the price before the discount and the saving as B&Q writes it ("Save £35"), the badge ("Offer", "Clearance", "Price nailed"), its picture, rating and review count, and its delivery and collection lines. Without tab, it reads the main Offers page. tabs lists the offer pages the site links to (Christmas offers, Tools & equipment offers, Clearance…), each with an id to pass back as tab. These pages change with B&Q's sales. has_next_page says when there is another page.

### How do I automatically list B&Q (diy.com) deals on diy.com?

Ask an AI agent connected to Reduck to run reduck/diy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/list_deals

### Is there a diy.com API to list B&Q (diy.com) deals?

You do not need one. "List B&Q (diy.com) deals" drives the real diy.com pages in a browser, so it works whether or not diy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, has_next_page, total_results.

### Do I need to be logged in to diy.com?

No. It only uses pages of diy.com that are reachable without signing in.

### Does it change anything on diy.com, or only read data?

It only reads. It looks things up on diy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diy.com/list_deals
