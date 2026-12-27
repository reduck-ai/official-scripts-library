# List Buscalibre Chile deals

Automatically list Buscalibre Chile deals on buscalibre.cl. List the products in the sales of Buscalibre Chile (buscalibre.cl), a bookshop. Without tab it reads the shop's deals page (Libros en oferta); tabs lists the publisher sales that page links to, each with its label and the highest discount it announces, and its id goes back as tab to read that sale, up to 100 products a page. Each deal has its id, ISBN, name, URL, author, edition details, price and price before the discount in Chilean pesos, the discount label, picture, rating, review count, condition and badges. A few products in a sale show no price before a discount: their list_price and discount are null. Pass next_cursor back as cursor for the next page. The site does not say which page is the last: the list ends with an empty page, whose next_cursor is null. The sales change with the season: take their ids from a recent call. An unknown sale is refused.

- Site: buscalibre.cl
- Address: `reduck/buscalibre.cl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buscalibre.cl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/list_deals
```

## Input

- `tab` (string, optional): A sale, by its id from tabs (for example prh-catalogo-completo). Omit for the deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Buscalibre Chile deals" do?

List the products in the sales of Buscalibre Chile (buscalibre.cl), a bookshop. Without tab it reads the shop's deals page (Libros en oferta); tabs lists the publisher sales that page links to, each with its label and the highest discount it announces, and its id goes back as tab to read that sale, up to 100 products a page. Each deal has its id, ISBN, name, URL, author, edition details, price and price before the discount in Chilean pesos, the discount label, picture, rating, review count, condition and badges. A few products in a sale show no price before a discount: their list_price and discount are null. Pass next_cursor back as cursor for the next page. The site does not say which page is the last: the list ends with an empty page, whose next_cursor is null. The sales change with the season: take their ids from a recent call. An unknown sale is refused.

### How do I automatically list Buscalibre Chile deals on buscalibre.cl?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/list_deals

### Is there a buscalibre.cl API to list Buscalibre Chile deals?

You do not need one. "List Buscalibre Chile deals" drives the real buscalibre.cl pages in a browser, so it works whether or not buscalibre.cl offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor.

### Do I need to be logged in to buscalibre.cl?

No. It only uses pages of buscalibre.cl that are reachable without signing in.

### Does it change anything on buscalibre.cl, or only read data?

It only reads. It looks things up on buscalibre.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buscalibre.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buscalibre.cl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buscalibre.cl/list_deals
