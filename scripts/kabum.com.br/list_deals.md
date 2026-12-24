# List KaBuM! deals

Automatically list KaBuM! deals on kabum.com.br. List the products on offer on KaBuM! (kabum.com.br, Brazil): the active offers of a campaign page (for example PLAY NO NATAL), one page of 60 at a time. Each deal has its code, URL, name, the PIX price the card shows, the struck price before the offer, the discount badge, the campaign and its end, the installment line, picture, stock line, rating and its count, free shipping, seller and brand. Prices are in Brazilian reais. Returns the deals pages the site links to in tabs; pass one tab id to read that page, else the campaign the home page shows first is read. A campaign with no active offer returns an empty list. Sponsored cards placed among the offers are left out.

- Site: kabum.com.br
- Address: `reduck/kabum.com.br/list_deals`
- Updated: 2026-12-21 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kabum.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example playnonatal). Omit for the campaign the home page shows first.
- `page` (integer, optional): Page of 60 deals. has_next_page says when to stop.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `ends_at` (string | null, optional)
- `tab_label` (string | null, optional): The campaign's name as its page writes it.
- `total_results` (integer | null, optional)

## FAQ

### What does "List KaBuM! deals" do?

List the products on offer on KaBuM! (kabum.com.br, Brazil): the active offers of a campaign page (for example PLAY NO NATAL), one page of 60 at a time. Each deal has its code, URL, name, the PIX price the card shows, the struck price before the offer, the discount badge, the campaign and its end, the installment line, picture, stock line, rating and its count, free shipping, seller and brand. Prices are in Brazilian reais. Returns the deals pages the site links to in tabs; pass one tab id to read that page, else the campaign the home page shows first is read. A campaign with no active offer returns an empty list. Sponsored cards placed among the offers are left out.

### How do I automatically list KaBuM! deals on kabum.com.br?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/list_deals

### Is there a kabum.com.br API to list KaBuM! deals?

You do not need one. "List KaBuM! deals" drives the real kabum.com.br pages in a browser, so it works whether or not kabum.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, ends_at, currency, tab_label, has_next_page, total_results.

### Do I need to be logged in to kabum.com.br?

No. It only uses pages of kabum.com.br that are reachable without signing in.

### Does it change anything on kabum.com.br, or only read data?

It only reads. It looks things up on kabum.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kabum.com.br/list_deals
