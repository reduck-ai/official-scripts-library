# List Gigantti deals

Automatically list Gigantti deals on gigantti.fi. List the products on gigantti.fi's deals page (Viikon parhaat tarjoukset), 48 a page, or on one of its campaign tabs (computers, gaming, TV and audio, phones, home appliances, clearance and the seasonal campaigns the page links). Each deal has its id (which Get Gigantti product takes), url, name, brand, price and the price before the discount in euros, the savings label, picture, stock line, rating and review count. Returns the tabs the page shows now, each with its id to pass back as tab, and next_cursor for the next page (null on the last one). deals is empty when the campaign has no product.

- Site: gigantti.fi
- Address: `reduck/gigantti.fi/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gigantti.fi/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/list_deals
```

## Input

- `tab` (string, optional): A campaign tab, by its id from tabs (for example kodinkoneet or varastontyhjennys). Omit for the main deals page.
- `cursor` (integer, optional): The page to read: next_cursor of the previous call, 1 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): EUR: every price is in euros, VAT included.
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)

## FAQ

### What does "List Gigantti deals" do?

List the products on gigantti.fi's deals page (Viikon parhaat tarjoukset), 48 a page, or on one of its campaign tabs (computers, gaming, TV and audio, phones, home appliances, clearance and the seasonal campaigns the page links). Each deal has its id (which Get Gigantti product takes), url, name, brand, price and the price before the discount in euros, the savings label, picture, stock line, rating and review count. Returns the tabs the page shows now, each with its id to pass back as tab, and next_cursor for the next page (null on the last one). deals is empty when the campaign has no product.

### How do I automatically list Gigantti deals on gigantti.fi?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/list_deals

### Is there a gigantti.fi API to list Gigantti deals?

You do not need one. "List Gigantti deals" drives the real gigantti.fi pages in a browser, so it works whether or not gigantti.fi offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor.

### Do I need to be logged in to gigantti.fi?

No. It only uses pages of gigantti.fi that are reachable without signing in.

### Does it change anything on gigantti.fi, or only read data?

It only reads. It looks things up on gigantti.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gigantti.fi/list_deals
