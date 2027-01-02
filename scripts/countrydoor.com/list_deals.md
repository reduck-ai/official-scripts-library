# List Country Door deals

Automatically list Country Door deals on countrydoor.com. List the products of countrydoor.com's Sale section, one page at a time, with their sale price, the price before the sale, badges, picture and rating. tabs lists the parts of the Sale section that its menu offers (Limited-Time Deals, Buy More and Save, Clearance, and the sale of each department), each with an id to pass back as tab to read that part only; without tab the whole Sale section is read. price is the first price of a card's range. Prices are in US dollars. An empty deals list means the part has no product today.

- Site: countrydoor.com
- Address: `reduck/countrydoor.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/countrydoor.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/list_deals
```

## Input

- `tab` (string, optional): The id of a part of the Sale section, from tabs (for example clearance). Default: the whole Sale section.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `page_size` (integer, optional): Results per page, as the site's View menu offers.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List Country Door deals" do?

List the products of countrydoor.com's Sale section, one page at a time, with their sale price, the price before the sale, badges, picture and rating. tabs lists the parts of the Sale section that its menu offers (Limited-Time Deals, Buy More and Save, Clearance, and the sale of each department), each with an id to pass back as tab to read that part only; without tab the whole Sale section is read. price is the first price of a card's range. Prices are in US dollars. An empty deals list means the part has no product today.

### How do I automatically list Country Door deals on countrydoor.com?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/list_deals

### Is there a countrydoor.com API to list Country Door deals?

You do not need one. "List Country Door deals" drives the real countrydoor.com pages in a browser, so it works whether or not countrydoor.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, has_next_page.

### Do I need to be logged in to countrydoor.com?

No. It only uses pages of countrydoor.com that are reachable without signing in.

### Does it change anything on countrydoor.com, or only read data?

It only reads. It looks things up on countrydoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/countrydoor.com/list_deals
