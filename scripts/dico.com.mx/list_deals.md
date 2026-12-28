# List Muebles Dico deals

Automatically list Muebles Dico deals on dico.com.mx. List the reduced products of Muebles Dico (dico.com.mx) from its deals pages, by default its liquidation page (Liquidación), in one of its regional stores, 40 a page: each product's URL, name, price to pay, the struck-through special and regular prices with their labels as the page writes them (for example "-12% OFF Precio Liquidación"), currency (MXN), picture, what the set includes and its colour variants. Returns the deals pages the store's menu links to in tabs: pass one id back as tab to read that page. An empty list when the page holds no product, which happens between sales.

- Site: dico.com.mx
- Address: `reduck/dico.com.mx/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dico.com.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/list_deals
```

## Input

- `tab` (string, optional): A deals page of the store, by its id from tabs (liquidacion). Default: the store's liquidation page.
- `page` (integer, optional): Result page, 40 products a page.
- `sort` (string, optional): Sort order, as the page's sorter offers it.
- `store` (string, optional): The regional store of dico.com.mx, as the site's city picker sets it: df (CDMX, Estado de México, Hidalgo, Morelos and others) or oriente (Chiapas, Guerrero and others). Prices can differ between stores.
- `direction` (string, optional): Sort direction. Default: the site's own.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `store` (string, optional)
- `currency` (string, optional)

## FAQ

### What does "List Muebles Dico deals" do?

List the reduced products of Muebles Dico (dico.com.mx) from its deals pages, by default its liquidation page (Liquidación), in one of its regional stores, 40 a page: each product's URL, name, price to pay, the struck-through special and regular prices with their labels as the page writes them (for example "-12% OFF Precio Liquidación"), currency (MXN), picture, what the set includes and its colour variants. Returns the deals pages the store's menu links to in tabs: pass one id back as tab to read that page. An empty list when the page holds no product, which happens between sales.

### How do I automatically list Muebles Dico deals on dico.com.mx?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/list_deals

### Is there a dico.com.mx API to list Muebles Dico deals?

You do not need one. "List Muebles Dico deals" drives the real dico.com.mx pages in a browser, so it works whether or not dico.com.mx offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, store, direction.

### What does it return?

It returns tab, url, page, tabs, deals, store, total, currency, has_next_page.

### Do I need to be logged in to dico.com.mx?

No. It only uses pages of dico.com.mx that are reachable without signing in.

### Does it change anything on dico.com.mx, or only read data?

It only reads. It looks things up on dico.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dico.com.mx/list_deals
