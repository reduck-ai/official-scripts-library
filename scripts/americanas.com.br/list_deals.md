# List Americanas deals

Automatically list Americanas deals on americanas.com.br. List the deals of Americanas' "oferta do dia" page (americanas.com.br): by default its mega offers shelf, or another deals shelf of the page (for example the lightning offers) by the id from tabs. Returns the shelves of the page in tabs (id, name, link to see them all, and the end of the countdown when the page shows one), and the products of the chosen shelf in deals, one page at a time: SKU id, name, URL, brand, price (the Pix price when there is one), list price (null when the card shows none), discount, currency, images, stock, rating, review count. Prices are in Brazilian reais. The shelves change with the store's campaigns; a shelf with no product today returns an empty list.

- Site: americanas.com.br
- Address: `reduck/americanas.com.br/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanas.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/list_deals
```

## Input

- `tab` (string, optional): The id of a shelf from tabs. Default: the first deals shelf of the page.
- `page` (integer, optional): Page of the shelf, as many products a page as the page's shelf shows.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "List Americanas deals" do?

List the deals of Americanas' "oferta do dia" page (americanas.com.br): by default its mega offers shelf, or another deals shelf of the page (for example the lightning offers) by the id from tabs. Returns the shelves of the page in tabs (id, name, link to see them all, and the end of the countdown when the page shows one), and the products of the chosen shelf in deals, one page at a time: SKU id, name, URL, brand, price (the Pix price when there is one), list price (null when the card shows none), discount, currency, images, stock, rating, review count. Prices are in Brazilian reais. The shelves change with the store's campaigns; a shelf with no product today returns an empty list.

### How do I automatically list Americanas deals on americanas.com.br?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/list_deals

### Is there a americanas.com.br API to list Americanas deals?

You do not need one. "List Americanas deals" drives the real americanas.com.br pages in a browser, so it works whether or not americanas.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, total_count, has_next_page.

### Do I need to be logged in to americanas.com.br?

No. It only uses pages of americanas.com.br that are reachable without signing in.

### Does it change anything on americanas.com.br, or only read data?

It only reads. It looks things up on americanas.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanas.com.br/list_deals
