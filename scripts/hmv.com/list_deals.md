# List hmv.com deals

Automatically list hmv.com deals on hmv.com. List the products hmv.com (HMV, UK) sells now on offer, from the offers pages of its Offers menu (The Big Sale, vinyl and CD offers, multibuys, technology offers). Without a tab, reads the first offers page of the menu that lists products. Returns one page of products: URL and id (Get hmv.com product takes the URL), name, artist, format, price in pounds, the price before the discount when the card shows "Was … Now …", the offer badge (a multibuy such as "Vinyl 3 for £66" has no price before the discount), and picture; plus tabs, the offers pages of the menu with their name and id: pass an id back as tab. Pass the next page number back as page while has_next_page is true.

- Site: hmv.com
- Address: `reduck/hmv.com/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.com/list_deals
```

## Input

- `tab` (string, optional): An id of tabs, such as hmv-offers/the-big-sale-on-music. Omit for the first offers page of the menu.
- `page` (integer, optional)
- `limit` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List hmv.com deals" do?

List the products hmv.com (HMV, UK) sells now on offer, from the offers pages of its Offers menu (The Big Sale, vinyl and CD offers, multibuys, technology offers). Without a tab, reads the first offers page of the menu that lists products. Returns one page of products: URL and id (Get hmv.com product takes the URL), name, artist, format, price in pounds, the price before the discount when the card shows "Was … Now …", the offer badge (a multibuy such as "Vinyl 3 for £66" has no price before the discount), and picture; plus tabs, the offers pages of the menu with their name and id: pass an id back as tab. Pass the next page number back as page while has_next_page is true.

### How do I automatically list hmv.com deals on hmv.com?

Ask an AI agent connected to Reduck to run reduck/hmv.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/list_deals

### Is there a hmv.com API to list hmv.com deals?

You do not need one. "List hmv.com deals" drives the real hmv.com pages in a browser, so it works whether or not hmv.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to hmv.com?

No. It only uses pages of hmv.com that are reachable without signing in.

### Does it change anything on hmv.com, or only read data?

It only reads. It looks things up on hmv.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.com/list_deals
