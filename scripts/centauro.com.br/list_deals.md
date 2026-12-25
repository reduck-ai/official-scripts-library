# List Centauro deals

Automatically list Centauro deals on centauro.com.br. List the products centauro.com.br, the Brazilian sports store, sells below their regular price: its Outlet by default, or another of its promotions (Mega Oferta, Black Friday and the others its filter offers) given as tab. Returns one page of 36 products, each with its Pix price, card price, the price before the discount and the discount, plus tabs, the promotions the site lists now with the id to pass back as tab, and the total pages. Prices are in Brazilian reais. A promotion with no product today returns an empty list.

- Site: centauro.com.br
- Address: `reduck/centauro.com.br/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centauro.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/list_deals
```

## Input

- `tab` (string, optional): The promotion to read, as an id of tabs: outlet (the default), megaoferta, blackfriday...
- `page` (integer, optional): Result page, 36 products each.
- `sort` (string, optional): Relevance, AscPrice (lowest price first) or DescPrice.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Centauro deals" do?

List the products centauro.com.br, the Brazilian sports store, sells below their regular price: its Outlet by default, or another of its promotions (Mega Oferta, Black Friday and the others its filter offers) given as tab. Returns one page of 36 products, each with its Pix price, card price, the price before the discount and the discount, plus tabs, the promotions the site lists now with the id to pass back as tab, and the total pages. Prices are in Brazilian reais. A promotion with no product today returns an empty list.

### How do I automatically list Centauro deals on centauro.com.br?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/list_deals

### Is there a centauro.com.br API to list Centauro deals?

You do not need one. "List Centauro deals" drives the real centauro.com.br pages in a browser, so it works whether or not centauro.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_pages, has_next_page.

### Do I need to be logged in to centauro.com.br?

No. It only uses pages of centauro.com.br that are reachable without signing in.

### Does it change anything on centauro.com.br, or only read data?

It only reads. It looks things up on centauro.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centauro.com.br/list_deals
