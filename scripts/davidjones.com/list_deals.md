# List David Jones deals

Automatically list David Jones deals on davidjones.com. List the reduced products of davidjones.com's Sale section (Australia, prices in AUD), one page of up to 24 at a time: id, URL, brand, name, sale price, price before the discount, the saving as the card writes it ("You save 30%"), the card's badge, pictures and average rating. tabs gives the places of the Sale menu (Clearance, Women, Men, Home, Beauty, offers of the moment...), each with the id to pass back as tab; without tab, the first place of that menu is read. Pages and sorts are those of the site. The places change with the site's events. When David Jones refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: davidjones.com
- Address: `reduck/davidjones.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidjones.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidjones.com/list_deals
```

## Input

- `tab` (string, optional): A place of the Sale menu, by its id from tabs (for example clearance or women). Omit for the first place of the menu.
- `page` (integer, optional): Page, 24 products a page. next_page is null on the last one.
- `sort` (string, optional): Sort order, as the site offers it. Omit for the site's default (Our Favourites).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)
- `total_results` (integer, required)
- `sort` (string | null, optional)

## FAQ

### What does "List David Jones deals" do?

List the reduced products of davidjones.com's Sale section (Australia, prices in AUD), one page of up to 24 at a time: id, URL, brand, name, sale price, price before the discount, the saving as the card writes it ("You save 30%"), the card's badge, pictures and average rating. tabs gives the places of the Sale menu (Clearance, Women, Men, Home, Beauty, offers of the moment...), each with the id to pass back as tab; without tab, the first place of that menu is read. Pages and sorts are those of the site. The places change with the site's events. When David Jones refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list David Jones deals on davidjones.com?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/list_deals

### Is there a davidjones.com API to list David Jones deals?

You do not need one. "List David Jones deals" drives the real davidjones.com pages in a browser, so it works whether or not davidjones.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, next_page, total_results.

### Do I need to be logged in to davidjones.com?

No. It only uses pages of davidjones.com that are reachable without signing in.

### Does it change anything on davidjones.com, or only read data?

It only reads. It looks things up on davidjones.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidjones.com/list_deals
