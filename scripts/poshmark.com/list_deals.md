# List Poshmark price drops

Automatically list Poshmark price drops on poshmark.com. List the listings of a Poshmark (US) department sorted by Recently Price Dropped, Poshmark's place for reduced listings, 48 per page: each listing's id, URL, title, price, struck-through original price, price drop percentage, cover picture, brand, size, NWT badge, shipping badge and seller. Without tab it reads the Women department; tabs lists the departments to pass back as tab. Pass next_page back as page for the next page; it is null after the last. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: poshmark.com
- Address: `reduck/poshmark.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/poshmark.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/poshmark.com/list_deals
```

## Input

- `tab` (string, optional): A department by its id from tabs (Women, Men, Kids, Home, Pets, Electronics). Omit for Women.
- `page` (integer, optional): Page of 48 listings; next_page of the previous call.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List Poshmark price drops" do?

List the listings of a Poshmark (US) department sorted by Recently Price Dropped, Poshmark's place for reduced listings, 48 per page: each listing's id, URL, title, price, struck-through original price, price drop percentage, cover picture, brand, size, NWT badge, shipping badge and seller. Without tab it reads the Women department; tabs lists the departments to pass back as tab. Pass next_page back as page for the next page; it is null after the last. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Poshmark price drops on poshmark.com?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/list_deals

### Is there a poshmark.com API to list Poshmark price drops?

You do not need one. "List Poshmark price drops" drives the real poshmark.com pages in a browser, so it works whether or not poshmark.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, next_page.

### Do I need to be logged in to poshmark.com?

No. It only uses pages of poshmark.com that are reachable without signing in.

### Does it change anything on poshmark.com, or only read data?

It only reads. It looks things up on poshmark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/poshmark.com/list_deals
