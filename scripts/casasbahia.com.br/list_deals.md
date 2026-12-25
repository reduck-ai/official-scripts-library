# List Casas Bahia deals

Automatically list Casas Bahia deals on casasbahia.com.br. List the deals of Casas Bahia (casasbahia.com.br, Brazil). Without a tab, it reads the limited-time offers of the home page (Aproveite Agora!), with the end of their countdown. tabs lists the store's other deals places, each with its id: the coupon page, the campaign pages of the home page's banners, and each department kept to its products reduced by 30% or more; pass an id as tab to read that place, 20 products a page. Each deal has its item code and link (Get Casas Bahia product takes either), name, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, picture, rating and review count. A campaign page can mix in products at their regular price: list_price is then null. Campaigns change often: an id no longer valid is refused or gives an empty list. When no limited-time offer runs, deals is empty.

- Site: casasbahia.com.br
- Address: `reduck/casasbahia.com.br/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casasbahia.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/list_deals
```

## Input

- `tab` (string, optional): The id of a deals place, from tabs, for example categoria-c73. Omit for the limited-time offers of the home page.
- `page` (integer, optional): Page of the tab, 20 products a page. The limited-time offers have one page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `ends_at` (string | null, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "List Casas Bahia deals" do?

List the deals of Casas Bahia (casasbahia.com.br, Brazil). Without a tab, it reads the limited-time offers of the home page (Aproveite Agora!), with the end of their countdown. tabs lists the store's other deals places, each with its id: the coupon page, the campaign pages of the home page's banners, and each department kept to its products reduced by 30% or more; pass an id as tab to read that place, 20 products a page. Each deal has its item code and link (Get Casas Bahia product takes either), name, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, picture, rating and review count. A campaign page can mix in products at their regular price: list_price is then null. Campaigns change often: an id no longer valid is refused or gives an empty list. When no limited-time offer runs, deals is empty.

### How do I automatically list Casas Bahia deals on casasbahia.com.br?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/list_deals

### Is there a casasbahia.com.br API to list Casas Bahia deals?

You do not need one. "List Casas Bahia deals" drives the real casasbahia.com.br pages in a browser, so it works whether or not casasbahia.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, ends_at, currency, total_count, has_next_page.

### Do I need to be logged in to casasbahia.com.br?

No. It only uses pages of casasbahia.com.br that are reachable without signing in.

### Does it change anything on casasbahia.com.br, or only read data?

It only reads. It looks things up on casasbahia.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casasbahia.com.br/list_deals
